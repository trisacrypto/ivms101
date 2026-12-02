# IVMS 101.2023 JSON Schemas

A [JSON Schema](https://json-schema.org/) for the [IVMS 101.2023 Specification](https://www.intervasp.org/): Forwarded to InterVASP for review and adoption.

## Why a JSON Schema is Important

There are two primary reasons a JSON schema is important:

1. To facilitate programatic data exchage between VASPs
2. To enable AI functionality to correctly generate IVMS101 documents

There are several implementations of IVMS 101 in the wild; 21 Analytics has produced a subset of the full spec that they validate at [ivmsvalidator.com](https://ivmsvalidator.com/). TRISA has also developed an implementation that covers the full spec, and made it compatible with the 21 Analytics version; however 21 Analytics requires the subset not the full spec. There are also some minor inconsistencies (addressed below in Notes and Issues) that can cause implementations to deviate from each other.

A JSON specification that is defined and hosted by InterVASP would create a reference specification that would be usable by all. Other data types such as YAML and XML could be transpiled into JSON and validated against the spec. This would eliminate any questions of compatibility and promote travel rule interoperability.

Additionally, AI models know and understand JSON and JSON schemas, and modern models can be given JSON schemas to produce outputs that match the schema. Having an IVMS 101 JSON schema would allow VASPs to implement AI more effectively in their travel rule solutions, and ensure that we can all work more quickly towards compliance activities.

## Bundling and Validation

The schema is split across several `*.schema.json` files that reference each other by `$id`. The [jsonschema CLI](https://github.com/sourcemeta/jsonschema) can bundle them into a single schema file and validate IVMS101 JSON files against them. To install `jsonschema`, follow the [installation instructions](https://github.com/sourcemeta/jsonschema#installation) in the jsonschema CLI repository.

Run the following commands from the root of this repository. The `--resolve . --extension .schema.json` options import every `*.schema.json` file in the repository so that the references between the schemas can be resolved.

### Bundling

To bundle `ivms.schema.json` and all of the schemas it references into a single schema file:

```
jsonschema bundle ivms.schema.json --resolve . --extension .schema.json > ivms101.bundle.json
```

Note that `--resolve .` searches subdirectories as well, so do not save the bundle inside the repository with a `.schema.json` extension; it would be imported alongside the schemas it was built from and the commands would fail with a `Conflicting schemas for the same identifier` error.

### Validation

To validate an IVMS101 JSON file against the bundled schema:

```
jsonschema validate ivms101.bundle.json examples/business_example_001.json
```

The bundle is self-contained, so no `--resolve` is needed. To validate without bundling first, use `ivms.schema.json` and resolve the other schemas:

```
jsonschema validate ivms.schema.json examples/business_example_001.json --resolve . --extension .schema.json
```

If the file is valid, `jsonschema` reports `1 validated, 1 passed, 0 failed`; otherwise it describes the validation errors and exits with a non-zero status. Add `--verbose` for per-file results when validating multiple files.

## Notes and Issues

1. The `Person` element `accountNumber` is a [0..n] list and could be named `accountNumbers`.
2. `LEIText` is validated by a regular expression and doesn't account for the check-digit or status in the GLEIF registry.
3. Instead of using `enum` type arrays, we preferred to use `oneOf` with `const` so that we could add descriptions to the enum types.
4. All codes except for `TransliterationMethodCode` are uppercase.
5. The `NaturalPerson` element `geographicAddress` is a [0..n] list and could be named `geographicAddresses`.
6. On p24 the Address element is defined `postcode` but on p26 it is defined as `postCode`. It is `postcode` in Business Example 1 on p55 - so that's what we went with.
7. `originator`, `beneficiary`, `originatingVASP`, `beneficiaryVASP`, and `transferPath` all have double nested keys per current JSON implementations of IVMS 101 -- however, InterVASP should clarify if these keys should be flattened or if they need to be keep nested for future addition of fields.
8. The originator `originatorPerson` is a list that contains at least one item and could be named `originatorPersons`.
9. The beneficiary `beneficiaryPerson` is a list that contains at least one item and could be named `beneficiaryPersons`.
10. The OriginatingVASP and BeneficiaryVASP data structures could be specified as LegalPerson instead of Person since no account numbers are needed; or can a VASP be a NaturalPerson?
11. In §5.2.4.1 the natural person name identifier type is listed as `naturalPersonNameIdentifierType` but in the examples it is `nameIdentifierType`; we have stuck with `nameIdentifierType` since current JSON implementations use that.
12. In §5.2.12.1 the legal person name identifier type is listed as `legalPersonNameIdentifierType` but the natural person name identifier type in the examples is `nameIdentifierType`.
13. The ivmsvalidator example below fails, see the example for the failure reasons.
14. Constraints C1 OriginatorInformationNaturalPerson and C4 OriginatorInformationLegalPerson only apply to the originator; does it also have to apply to the originating VASP?

## Examples

### Business Example 1 -- §8.1

See [examples/business_example_001.json](examples/business_example_001.json).

VASP A, on behalf of originator Alice Smith, transfers 1BTC to Bob Barnes, who holds a custodial wallet with VASP B.

#### Originator

Dr Alice Smith is an American national residing at 1 Weathering Views, 24 Potential Street, 91765, Walnut, California USA. She was born on the 25th of February 1990.

#### Beneficiary

Mr. Bob Barnes is a Canadian national residing at 42 St Johns Close, Pershing Wells, PW3 9NZ London, UK. He was born on the 14th of January 1963 in London, Ontario.

#### Originating VASP

VASP A is a financial institution providing covered VA activities. For the purposes of sharing identification information per Recommendation 16, VASP A uses the geographic address of the customer. The VASP has also been assigned an LEI, which is 3M5E1GQKGL17HI8CPN20.

### Business Example 2 -- §8.2

See [examples/business_example_002.json](examples/business_example_002.json).

VASP C, on behalf of originator 吴信利 (Xinli Wu), transfers 1 ETH to ABC Limited (trading as CBA Trading), which holds a custodial wallet with VASP D. VASP C routes ETH transfers through the intermediary VASP E.

#### Originator

吴信利 (Xinli Wu) is a Chinese national residing in Dar es Salaam, Tanzania. He operates as a sole trader, contracting for a multi-national construction firm in providing civil engineering expertise. Xinli Wu is registered as such under his own name by the Business Registrations and Licensing Agency (BRELA), registration number 446005. Xinli Wu uses VASP C for safekeeping, exchanging and remittances of virtual assets used in a business capacity.

#### Beneficiary

ABC Limited also goes by the registered trading name of CBA Trading in Santiago, Chile. The beneficiary holds a managed wallet with VASP D.

#### Originating VASP

VASP C serves as an exchange for virtual assets, custodial wallet provider and provides a means to send and receive virtual assets. Each managed wallet is assigned a unique identifier. For the purposes of sharing identification information per Recommendation 16, VASP C uses the national identifier of the customer.

#### Transfer Path

VASP C routes ETH transfers through the intermediary VASP E.

### IVMS Validator Example

See [examples/ivmsvalidator.json](examples/ivmsvalidator.json)

This example JSON is from [ivmsvalidator.com](https://ivmsvalidator.com/).

Note that this example fails for the following reasons:

1. No `payloadMetadata` field with `payloadVersion`.
2. Uses `originatorPersons`/`beneficiaryPersons` rather than `originatorPerson`/`beneficiaryPerson`.