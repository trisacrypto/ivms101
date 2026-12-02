# IVMS 101.2023 JSON Schemas

JSON Schema for the [IMVS 101.2023 Specification](https://www.intervasp.org/): Forwarded to InterVASP for Review and Adoption.


## Notes and Issues

1. The `Person` element `accountNumber` is a [0..n] list and could be named `accountNumbers`.
2. `LEIText` is validated by a regular expression and doesn't account for the check-digit or status in the GLEIF registry.
3. Instead of using `enum` type arrays, we preferred to use `oneOf` with `const` so that we could add descriptions to the enum types.
4. All codes except for `TransliterationMethodCode` are uppercase.
5. The `NaturalPerson` element `geographicAddress` is a [0..n] list and could be named `geographicAddresses`.
6. On p24 the Address element is defined `postcode` but on p26 it is defined as `postCode`.
7. `originator`, `beneficiary`, `originatingVASP`, `beneficiaryVASP`, and `transferPath` all have double nested keys per current JSON implementations of IVMS 101 -- however, InterVASP should clarify if these keys should be flattened or if they need to be keep nested for future addition of fields.
8. The originator `originatorPerson` is a list that contains at least one item and could be named `originatorPersons`.
9. The beneficiary `beneficiaryPerson` is a list that contains at least one item and could be named `beneficiaryPersons`.
10. The OriginatingVASP and BeneficiaryVASP data structures could be specified as LegalPerson instead of Person since no account numbers are needed; or can a VASP be a NaturalPerson?