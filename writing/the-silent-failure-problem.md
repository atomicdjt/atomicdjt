[Substack](https://davidturnerwrites.substack.com/p/the-silent-failure-problem-why-passing) · [DEV Community](https://dev.to/atomicdjt/the-silent-failure-problem-why-passing-tests-is-not-proof-of-correctness-3jif) · [Medium](https://medium.com/@david-turner/the-silent-failure-problem-why-passing-tests-is-not-proof-of-correctness-6bda37e6c10e)

# The Silent Failure Problem: Why Passing Tests Is Not Proof of Correctness

### What investigating numerical precision, query optimization and machine learning infrastructure reveals about the limits of software verification.

Software does not need to crash to fail.

It can return a successful status code, satisfy its type system, pass thousands of automated tests, complete an expensive computational workload and produce a result that looks entirely reasonable.

And still be wrong.

These failures are particularly dangerous because they do not announce themselves. There is no exception to investigate, no failed deployment to roll back, no obvious indication that something has gone wrong. The system continues operating, and its outputs continue informing decisions.

The failure is not necessarily in execution. It is in meaning.

While investigating correctness problems in open-source computational infrastructure, including Apache DataFusion and Dask, I encountered variations of a recurring engineering problem: assumptions that are valid within one computational context can become invalid when transferred into another.

Equality does not always imply interchangeability. Numerical conversion does not always preserve identity. A change in representation does not necessarily preserve meaning.

These distinctions can determine whether a system returns the correct answer or silently produces an incorrect one.

They also expose a fundamental limitation of conventional software testing.

**A passing test suite establishes that a system satisfied the conditions we chose to examine. It does not establish that we chose the right conditions.**

## 1. The four dimensions of correctness

Software engineering frequently treats correctness as a single property. In practice, it is useful to distinguish at least four dimensions.

| Dimension | Fundamental question |
|---|---|
| Implementation coverage | Which portions of the implementation have been exercised? |
| Specification coverage | Which behavioral requirements and invariants have been examined? |
| Numerical correctness | Do computations preserve the required mathematical and numerical properties? |
| Semantic correctness | Does the result retain its intended meaning throughout execution? |

These dimensions overlap, but none is an adequate substitute for the others.

A test suite can execute every branch of a function without examining the numerical boundary at which its assumptions break.

A computation can produce a mathematically reasonable approximation while violating an application-level requirement for exact identity.

An optimization can preserve the apparent values of a dataset while changing an ordering property required by a downstream operation.

A machine learning implementation can successfully process two representations of the same dataset without guaranteeing that they are interpreted equivalently.

This is why the distinction between implementation coverage and specification coverage matters.

Implementation coverage asks whether the code was executed.

Specification coverage asks whether the relevant promises were tested.

The former is relatively easy to quantify. The latter requires understanding what the system is supposed to preserve, including properties that may not be explicitly documented.

High implementation coverage can therefore coexist with substantial uncertainty about correctness.

## 2. Case study: When equality does not imply interchangeability

One particularly instructive example emerged during my investigation of floating-point ordering in Apache DataFusion, an extensible query engine built on Apache Arrow.

Consider two floating-point values:

```python
positive_zero = 0.0
negative_zero = -0.0

assert positive_zero == negative_zero
```

The assertion passes.

Under ordinary floating-point numerical equality, positive and negative zero compare as equal.

Their representations, however, remain distinguishable:

```python
import math

assert math.copysign(1.0, positive_zero) == 1.0
assert math.copysign(1.0, negative_zero) == -1.0
```

This is not a defect in floating-point arithmetic. Signed zero is an intentional property of IEEE 754 floating-point representation.

The problem arises when equality established under one operation is interpreted as equivalence under another.

In the DataFusion execution path I investigated, SQL equality could match positive and negative zero, while the physical sort comparator distinguished them.

That distinction creates a subtle query optimization problem.

Consider a table declared to be ordered by its `day` column:

| f | day |
|---:|---:|
| +0.0 | 1 |
| -0.0 | 2 |

Now consider the query:

```sql
SELECT f, day
FROM filter_zeros
WHERE f = 0.0
ORDER BY f, day;
```

Both rows satisfy the filter.

An optimizer might infer that `f` is constant throughout the filtered result. If every row has an equivalent value for `f`, ordering by `f` appears redundant. The existing ordering by `day` might then appear sufficient.

But under the physical comparator involved in this case, negative zero sorts before positive zero.

The ordering required by that comparator is therefore:

| f | day |
|---:|---:|
| -0.0 | 2 |
| +0.0 | 1 |

Eliminating the physical sort can change the result.

The underlying problem is not that the filter evaluates equality incorrectly. Nor is it that the comparator necessarily implements an invalid ordering.

The problem is the inference connecting them.

The optimizer transfers a guarantee from one semantic domain into another without establishing that the guarantee remains valid.

For this ordering optimization, consider the implication below. Compare is the physical sort comparator and Equality is the SQL predicate on the values being compared.

```text
Equality(a, b) implies Compare(a, b) == 0
```

For the signed-zero case, that implication does not hold.

### The importance of testing the invariant

My proposed correction in [Apache DataFusion pull request #28233](https://github.com/apache/datafusion/pull/28233) addresses this distinction by restricting the propagation of equality-derived ordering equivalences.

The investigation extended beyond ordinary filtering to inner joins, predicate-derived constants and Parquet filter pushdown. A reviewer identified an additional pushdown pathway, helping reveal why a centralized semantic check was preferable to isolated safeguards.

The regression coverage includes multiple floating-point widths, ascending and descending ordering, literal and column equality, and physical execution plan assertions.

It also includes control cases to ensure that valid optimizations remain available.

The pull request reports 14,219 passing workspace tests and 15 ignored on its [fork CI run](https://github.com/atomicdjt/datafusion/actions/runs/50445938552), alongside additional SQL logic, fuzz, formatting and static analysis checks. As of December 25, 2026, the PR was open and unmerged. A reviewer had raised concerns about the complexity of the change. The fork results provide evidence for the proposed revision. Upstream acceptance and merge-queue validation remain outstanding.

Those results support the proposed correction. They do not establish correctness for every execution path.

The broader lesson is independent of the patch's eventual disposition:

**An equivalence relation is only useful within the domain in which its equivalence has been established.**

A query optimizer must not confuse equality under a predicate with interchangeability under every operation that might subsequently consume that information.

## 3. Case study: When an identifier stops being itself

A different manifestation of the same underlying problem appeared in my investigation of automatic SQL partitioning in Dask.

Large datasets are frequently divided into partitions so that processing can be distributed across multiple workers.

When partitioning a SQL table using an integer index, a system may determine the minimum and maximum index values and interpolate intermediate partition boundaries.

Conceptually, this is straightforward.

The difficulty emerges when integer boundaries are calculated through floating-point arithmetic.

Consider this minimal Python example:

```python
identifier = 2**53 + 1

converted = int(float(identifier))

print(identifier)
print(converted)

assert identifier != converted
```

The output is:

```text
9007199254740993
9007199254740992
```

A standard binary64 floating-point number has 53 bits of significand precision, including the implicit leading bit.

All integers through 2^53 are exactly representable, but beyond that threshold, not every consecutive integer can be represented.

For approximate numerical calculations, this limitation is often acceptable.

For database identifiers, it can be catastrophic.

An identifier is not an approximate measurement. Its exact value is part of its meaning.

Changing an identifier by one is not necessarily a small error. It can change which entity the identifier refers to, or whether that entity is retrieved at all.

### A small conversion with potentially large consequences

The reported example in my [Dask pull request #12742](https://github.com/dask/dask/pull/12742) involved the integer identifier:

```text
23849864652850694
```

During the affected boundary calculation, it became:

```text
23849864652850696
```

A numerical difference of two may appear negligible relative to the magnitude of the original number.

The following illustrative lower-bound predicate shows how a SQL partition can exclude records.

```sql
WHERE id >= 23849864652850696
```

If the intended lower boundary was `23849864652850694`, records can be silently excluded.

No exception is required. The SQL statement remains valid. The database returns a legitimate result for the predicate it received.

The error occurred earlier, when the intended predicate was transformed into a different one.

This is an important distinction: **a computational component can execute its immediate instructions correctly while the overall system produces an incorrect result.**

### Preserving the semantic domain

The proposed Dask correction uses exact integer arithmetic for integer partition boundaries rather than routing them through floating-point interpolation.

A simplified version of the underlying approach is:

```python
def integer_divisions(lo, hi, partitions):
    if partitions <= 0:
        raise ValueError("partitions must be positive")

    if hi < lo:
        raise ValueError("invalid interval")

    return [
        lo + ((hi - lo) * i) // partitions
        for i in range(partitions + 1)
    ]
```

Python integers provide arbitrary-precision arithmetic, allowing intermediate calculations to remain exact even when the original interval spans the signed 64-bit integer range.

The implementation must also preserve the correct endpoint and interval inclusion rules.

Dask's SQL reader uses an inclusive lower bound and an exclusive upper bound for each intermediate partition. The final partition also includes its upper bound. The predicate above illustrates the lower-bound error and is not the complete generated SQL. The [SQL reader source](https://github.com/dask/dask/blob/b4ef5ed077ac91d30f9b462ba351064cb6db222b/dask/dataframe/io/sql.py) shows the endpoint conditions.

The important invariant is not simply that the divisions are numerically close to their intended values.

It is that the partitioned query retrieves the same records, with the same multiplicities, as the corresponding unpartitioned query against an unchanged dataset.

As of December 25, 2026, the proposed correction was open and unmerged.

The lesson, however, is general: the appropriate numerical representation depends on the semantic contract of the data.

An approximation that is acceptable for a physical measurement may be unacceptable for an identifier, timestamp, financial quantity or discrete partition boundary.

## 4. Case study: Representation is not meaning

A related challenge appears in scientific computing and machine learning infrastructure.

Consider a dense matrix:

```text
0    3    0
0    0    7
```

A sparse representation can store the nonzero entries and their locations without explicitly storing every zero.

This can dramatically reduce memory requirements.

But the absence of a stored entry is not necessarily the absence of a value.

For a conventional numerical sparse matrix, an unstored entry represents zero.

Zero is also not equivalent to a missing value.

And an explicitly stored zero should ordinarily have the same numerical meaning as an implicit zero.

These distinctions become important when implementing algorithms involving feature binning, histogram accumulation, missing-value routing and prediction.

In my proposed [scikit-learn contribution #35380](https://github.com/scikit-learn/scikit-learn/pull/35380), I explored native sparse input support for histogram-based gradient boosting. The proposal covers numerical sparse input and was open and unmerged as of December 25, 2026. Sparse categorical features remain unsupported in the proposal.

The engineering challenge was not merely to accept a sparse data structure.

It was to preserve the intended behavior of the algorithm while changing how its input was represented and processed.

For example:

- Implicit zeros must contribute to the appropriate numerical bins.
- Explicit zeros must retain the same meaning as implicit zeros.
- Stored NaN values must remain distinguishable from ordinary zeros.
- Duplicate sparse entries must be interpreted according to the matrix's numerical semantics.

A sparse implementation can be faster or more memory-efficient while being incorrect if these conditions are not preserved.

The proposed contribution is an enhancement, not evidence of an existing defect in scikit-learn. It illustrates the verification obligations that arise when introducing a new computational representation.

The general principle is that representational equivalence must be established at the level of observable behavior.

Two inputs that encode the same mathematical object should produce equivalent results when the algorithm's contract requires it, subject to appropriate numerical tolerances and documented sources of nondeterminism.

## 5. A recurring pattern: Semantic transfer failure

The preceding examples involve different software systems and different technical mechanisms.

Yet they share a recognizable structure.

| Context | Original guarantee | Invalid or unverified transfer |
|---|---|---|
| Query optimization | Values compare as equal | Values are interchangeable under sorting |
| SQL partitioning | Integer values identify exact boundaries | Floating-point interpolation preserves those boundaries |
| Sparse computation | Unstored entries represent zero | Unstored entries can be ignored without changing computation |

I use the term **semantic transfer failure** to describe this class of engineering problem.

This is a descriptive framework, not a claim that the underlying phenomenon is new. It intersects with established concepts in numerical analysis, programming language semantics, compiler correctness and software verification.

A semantic transfer failure occurs when a property established within one representation, operation or abstraction is relied upon in another context where that property has not been shown to hold.

The typical sequence is straightforward:

1. A component establishes a property.
2. Another component consumes that property.
3. An optimization, conversion or transformation relies on it.
4. The property is weaker than the consuming component assumes.
5. Execution succeeds while the intended invariant is violated.

This pattern is especially relevant in systems built from multiple abstraction layers.

Database engines translate logical operations into physical execution plans. Machine learning libraries translate mathematical operations into optimized numerical kernels. Distributed computing systems translate global computations into partitioned execution.

At each boundary, information is transformed.

The correctness question is not simply whether each transformation is locally valid.

It is whether the transformations collectively preserve the properties required by the system's external contract.

## 6. Why conventional testing misses these failures

Conventional example-based testing remains indispensable.

A well-designed regression test can preserve knowledge of a previously discovered defect and prevent its recurrence.

But example-based testing depends on anticipating relevant inputs and expected outputs.

Consider the following test:

```python
def convert_identifier(value):
    return int(float(value))


def test_identifier_conversion():
    assert convert_identifier(1) == 1
    assert convert_identifier(100) == 100
    assert convert_identifier(1_000_000) == 1_000_000
```

Every assertion passes.

The implementation may achieve complete statement coverage.

Yet it violates the intended identity-preservation contract:

```python
def test_large_identifier():
    value = 2**53 + 1

    assert convert_identifier(value) == value
```

The difference between the two tests is not implementation coverage.

It is specification coverage.

The first test examines familiar values. The second examines the boundary at which the implementation's representation ceases to preserve the required property.

This illustrates three structural limitations of conventional testing.

First, test inputs frequently reflect ordinary usage rather than adversarial boundaries.

Second, test assertions often encode the implementation's apparent behavior instead of independently established requirements.

Third, tests can verify components in isolation while missing invalid assumptions exchanged between components.

A large test suite may therefore provide considerable confidence within the regions it examines while leaving important semantic boundaries unexplored.

The problem is not that automated testing is ineffective.

The problem is treating its results as stronger evidence than its design justifies.

## 7. Differential testing: Compare independent execution paths

Differential testing evaluates multiple implementations or execution strategies against the same input.

Instead of relying exclusively on a manually specified expected output, it investigates discrepancies between systems that should behave equivalently.

For a query engine, useful comparisons might include:

- Optimized execution versus a trusted reference execution.
- Predicate pushdown enabled versus disabled.
- Partitioned execution versus unpartitioned execution.
- Different execution plans implementing the same logical operation.

For machine learning infrastructure, comparisons might involve dense and sparse representations, CPU and accelerator implementations, or reference and optimized numerical kernels.

The following simplified example illustrates the approach:

```python
def exact_reference(value):
    return value


def candidate(value):
    return int(float(value))


for value in range(2**53 - 4, 2**53 + 5):
    expected = exact_reference(value)
    actual = candidate(value)

    if expected != actual:
        print(value, expected, actual)
```

The reference implementation establishes the identity-preservation contract independently of the candidate's conversion strategy.

The comparison exposes failures without requiring a separate hand-written assertion for every integer.

Differential testing is particularly powerful when the implementations have sufficiently independent failure modes.

However, agreement does not prove correctness. Two implementations can share the same incorrect assumption.

Disagreement is also not automatically evidence of a defect. Different floating-point reduction orders, for example, may produce legitimate numerical variation.

A meaningful differential test therefore requires an explicit equivalence criterion.

What must remain identical? What may vary? Under which conditions?

Without those answers, differential testing can generate noise rather than insight.

## 8. Metamorphic testing: Verify relationships between executions

Some computational systems are difficult to test because the correct output is expensive or impossible to calculate independently for arbitrary inputs.

This is known as the test oracle problem.

Metamorphic testing addresses it by examining relationships that should hold between related executions.

Rather than asking whether a single output is correct, it asks whether outputs respond correctly to a controlled transformation.

Consider a function that returns the records belonging to a closed integer interval.

If that interval is divided into adjacent partitions, the combined partition results should match the original result, provided the source data remains unchanged and the interval boundaries are handled correctly.

A simplified test might look like this:

```python
from collections import Counter


def select(records, lo, hi):
    return [x for x in records if lo <= x <= hi]


records = [
    2**53,
    2**53 + 1,
    2**53 + 1,
    2**53 + 2,
]

lo = 2**53
mid = 2**53 + 1
hi = 2**53 + 2

whole = select(records, lo, hi)

left = select(records, lo, mid - 1)
right = select(records, mid, hi)

assert Counter(whole) == Counter(left + right)
```

The use of `Counter` is intentional.

A set comparison could conceal duplicated records. A simple row-count comparison could conceal a missing record replaced by an unintended duplicate.

The invariant must capture the actual requirement: preservation of record identity and multiplicity.

Other useful metamorphic relations include:

| System | Transformation | Expected relationship |
|---|---|---|
| Query engine | Enable or disable an optimization | Equivalent results under the query's contract |
| Distributed computation | Change partition count | Preserve required result semantics |
| Sparse computation | Convert between equivalent representations | Preserve required numerical behavior |
| Serialization | Encode and decode a value | Preserve required information |
| AI evaluation | Reorder independent evaluation samples | Preserve deterministic aggregate metrics under controlled conditions |

These relationships are not universally valid without qualification.

For example, distributed floating-point reductions can legitimately vary with execution order, and stochastic AI evaluations may require statistical rather than exact comparisons.

The value of metamorphic testing lies in making those assumptions explicit.

It converts an abstract expectation of correctness into a relationship that can be examined experimentally.

## 9. Property-based testing: Explore the space of possible failures

Property-based testing begins with a general behavioral property and generates inputs intended to challenge it.

Instead of specifying a handful of identifiers, a test can assert that every generated identifier must survive a conversion unchanged.

Using the Python library Hypothesis:

```python
from hypothesis import given, strategies as st


def convert_identifier(value):
    return int(float(value))


@given(
    st.integers(
        min_value=2**53 - 16,
        max_value=2**53 + 16,
    )
)
def test_identifier_identity(value):
    assert convert_identifier(value) == value
```

This test examines a deliberately selected boundary where the representation is known to become lossy.

Hypothesis can also shrink failing examples, helping isolate a smaller counterexample.

A more useful property for an exact integer partitioning implementation might verify that:

- The first boundary equals the minimum value.
- The last boundary equals the maximum value.
- Boundaries remain monotonically nondecreasing.
- Every record in the original interval appears in exactly one partition.

The important design decision is not simply to generate more inputs.

It is to generate inputs that challenge the system's semantic assumptions.

Uniformly sampling a large numerical domain can be less informative than concentrating on carefully chosen boundaries.

For computational infrastructure, those boundaries frequently include:

- Positive and negative zero.
- NaN and infinity.
- Integer precision transitions.
- Minimum and maximum representable values.
- Empty and singleton collections.
- Repeated and missing values.
- Sparse and dense representations.
- Partition boundaries.
- Type conversions and serialization round trips.

Property-based testing does not eliminate the need for domain knowledge.

It makes domain knowledge executable.

## 10. A practical framework for semantic correctness

The investigations discussed here suggest a verification strategy organized around semantic contracts rather than implementation structure alone.

I propose five complementary stages.

### Stage 1: Identify the invariant

Begin by establishing what the system must preserve.

Examples include exact identifier identity, record multiplicity, ordering guarantees, numerical tolerances and equivalence between representations.

An invariant should be specific enough that a violation can be demonstrated.

“Produces correct results” is not an adequate invariant.

“Every record retrieved by the unpartitioned query appears exactly once per original occurrence in the combined partition results” is considerably more useful.

### Stage 2: Map the semantic boundaries

Identify where the relevant information changes representation or computational context.

These boundaries might include:

- Integer-to-floating-point conversion.
- Logical-to-physical query planning.
- Dense-to-sparse conversion.
- Local-to-distributed execution.
- Serialization and deserialization.
- Model output interpretation.
- Checkpoint restoration.

For each boundary, identify the assumptions made by the receiving component.

### Stage 3: Challenge the assumptions

Construct inputs for which those assumptions are most likely to fail.

Do not merely increase test volume.

Target precision thresholds, degenerate inputs, unusual combinations of valid values and transitions between execution strategies.

Ask what would happen if two values were equal under one operation but distinguishable under another.

Ask whether an approximation could accidentally become an identifier.

Ask whether missing information and an implicit default value could be confused.

### Stage 4: Establish independent evidence

Use differential, metamorphic and property-based testing to examine the invariant through multiple perspectives.

Where feasible, compare against a simpler reference implementation.

Preserve failing inputs, execution configurations and expected behavior.

A minimal reproducer is especially valuable because it reduces the number of assumptions required to understand the defect.

### Stage 5: Verify the correction and its controls

A successful patch should demonstrate more than the disappearance of the original failure.

It should establish that the regression test fails against the affected implementation and passes against the corrected one.

It should also examine related pathways and preserve legitimate behavior outside the failing case.

For optimization defects, this includes confirming that necessary optimizations are not indiscriminately disabled.

For numerical defects, it includes examining precision, performance and boundary behavior.

For representation changes, it includes confirming that equivalent inputs remain equivalent.

The objective is not merely to fix a counterexample.

It is to strengthen the evidence that the underlying invariant is preserved.

## 11. The implications for autonomous AI systems

The silent failure problem becomes especially consequential when computational systems are controlled by autonomous AI agents.

An agent may interact with databases, execute code, process research evidence, invoke external tools and generate recommendations.

Each component introduces additional semantic boundaries.

A tool can return a successful response while omitting required records.

A checkpoint can be restored without preserving every relevant execution property.

A validation routine can pass while examining only a subset of the intended requirements.

A model can then interpret these successful execution signals as evidence that its overall task has been completed correctly.

This creates a distinction between **execution success and objective satisfaction**.

Consider an AI agent instructed to investigate a software defect, implement a correction and validate the result.

The agent reports:

```text
Implementation complete.
All tests passed.
No errors detected.
```

These statements may accurately describe its execution.

They do not establish that the defect was correctly understood, that the tests exercised the affected behavior, or that the patch preserved unrelated functionality.

An agent that generates both an implementation and its verification procedure can also reproduce the same incorrect assumption in both.

The resulting agreement may appear reassuring while providing limited independent evidence.

This is not unique to AI-generated software. Human engineers can make the same mistake.

Autonomous systems can nevertheless amplify it by producing implementations, tests, reports and downstream decisions at greater speed and scale.

Reliable AI engineering therefore requires more than better models or more extensive automated execution.

It requires verification architectures that distinguish:

- A completed action from a satisfied objective.
- A successful tool response from a correct result.
- A generated test from an independent behavioral requirement.
- An internally consistent explanation from externally supported evidence.

The most consequential question is not whether the agent believes its work is complete.

It is whether another system or investigator can establish that the required properties were preserved.

## 12. Beyond the green checkmark

None of this diminishes the importance of automated testing.

A passing test suite is valuable evidence. Regression tests are essential. Continuous integration, static analysis, fuzz testing and reproducible execution are foundational engineering practices.

The mistake is interpreting these mechanisms as conclusive guarantees.

Software correctness is not a binary condition revealed by a green checkmark.

It is a relationship between implementation behavior and a set of requirements, assumptions and environmental conditions.

The strength of our confidence depends on how well those requirements have been articulated, how effectively their boundaries have been examined, and how independently the resulting evidence can be verified.

Formal verification can establish stronger guarantees for precisely specified properties, but even formal proofs depend on the adequacy of their specifications and assumptions.

No verification method can compensate for a requirement that was never recognized.

This is why some of the most valuable engineering work occurs before the first regression test is written.

It occurs when someone notices that two apparently equivalent concepts are not actually equivalent.

When a numerical approximation is recognized as a violation of identity.

When a representation change is understood as a potential change in meaning.

When a successful execution is distinguished from a correct result.

The next time a system reports that every test has passed, the appropriate question is not whether we should trust the tests.

It is what, precisely, those tests have established.

And what they have not.

### References and technical resources

**Open-source investigations**

- Apache DataFusion — [PR #28233: Preserve float ordering across equality](https://github.com/apache/datafusion/pull/28233).
- Dask — [PR #12742: Integer precision in SQL partitioning](https://github.com/dask/dask/pull/12742).
- scikit-learn — [PR #35380: Sparse input support for histogram gradient boosting](https://github.com/scikit-learn/scikit-learn/pull/35380).

**Foundational and methodological resources**

- Goldberg, D. (1991). [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://doi.org/10.1145/103162.103163). *ACM Computing Surveys*, 23(1), 5–48.
- McKeeman, W. M. (1998). [Differential Testing for Software](https://www.cs.tufts.edu/comp/150FP/archive/bill-mckeeman/DifferentailTesting.pdf). *Digital Technical Journal*, 10(1), 100–107.
- Claessen, K., & Hughes, J. (2000). [QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs](https://doi.org/10.1145/351240.351266). *Proceedings of the Fifth ACM SIGPLAN International Conference on Functional Programming*, 268–279.
- Chen, T. Y., Kuo, F.-C., Liu, H., Poon, P.-L., Towey, D., Tse, T. H., & Zhou, Z. Q. (2018). [Metamorphic Testing: A Review of Challenges and Opportunities](https://doi.org/10.1145/3143561). *ACM Computing Surveys*, 51(1), Article 4, 1–27.
- [IEEE 754-2019: Standard for Floating-Point Arithmetic](https://standards.ieee.org/standard/754-2019.html).
- [Hypothesis documentation](https://hypothesis.readthedocs.io/).

*Technical disclosure: The open-source contributions discussed in this article involved AI-assisted engineering. Their public pull requests contain the proposed changes, verification reports and review history. The Python examples are simplified demonstrations of the underlying principles rather than reproductions of the complete production implementations.*
