# 1.2.1

* ID-320: Validator v1.0.88 Update and v1.2.1 in https://github.com/inferno-framework/us-core-test-kit/pull/310

# 1.2.0

* Execution scripts update by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/301
* ID-245: Correct documented number of Screening Assessment Categories by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/303
* ID-254: Validate referenced resources against versioned target profiles by @alexd-leaporbit in https://github.com/inferno-framework/us-core-test-kit/pull/305
* ID-254: Only version target profiles from the group's own IG by @alexd-leaporbit in https://github.com/inferno-framework/us-core-test-kit/pull/306

# 1.1.6

* Update execution scripts by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/297
* Fix unescaped parens in v5.0.1 Birth Sex message filters by @smunini in https://github.com/inferno-framework/us-core-test-kit/pull/298
* ID-225: fix 610 message filters by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/299

# 1.1.5

* Fix a bug in the client tests proxying.

# 1.1.4

* Adjust v5.0.1 validator message filters for v5.0.1 based on validator version v1.0.79.

# 1.1.3

* ID-45/95: execution scripts and updated validator version by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/287

# 1.1.2

* ID-134 Gem updates and FHIR:reference guard rail that filters out codeableConcept from being passed in FHIR:Reference only functions by @FlexonyoPizza in 
https://github.com/inferno-framework/us-core-test-kit/pull/291
* ID-98 Replace Replace "ASTP" with "ONC" by @FlexonyoPizza in 
https://github.com/inferno-framework/us-core-test-kit/pull/288
* Check for client generator diff in CI by @holmesie in 
https://github.com/inferno-framework/us-core-test-kit/pull/289
* Fix type_slices method using correct elements variable by @yunwwang in 
https://github.com/inferno-framework/us-core-test-kit/pull/286


# 1.1.1

* ID-30: Handle relative bundle references during granular scope tests by @ljtucker in https://github.com/inferno-framework/us-core-test-kit/pull/282
* ID-34: ignore resource-level scopes during granular scope query-in-scope evaluation by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/281
* ID-28: Handle nil Provenance.target in DocumentReference tests by @abhinandan2012 in https://github.com/inferno-framework/us-core-test-kit/pull/284

# 1.1.0

* ID-8: Relax Granular Scope Tests to Allow Pre-filtering of searches by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/279
* FI-4268 Allow client read test to accept multiple resource ids by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/275
* FI-4216 Add US Core v8 client testing by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/274
* FI-3815: Update Test Kit with new RSpec features by @Shaumik-Ashraf in https://github.com/inferno-framework/us-core-test-kit/pull/273


# 1.0.0
* FI-4221 Remove codes other than sdoh from MustSupport for Condition.category:screening-assessment by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/268
* FI-4214 Add US Core v8 to README by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/266
* FI-4244: Update inferno_core by @Jammjammjamm in https://github.com/inferno-framework/us-core-test-kit/pull/271
* FI-4182 Remove inferno@groups.mitre.org email from gemspec by @arscan in https://github.com/inferno-framework/us-core-test-kit/pull/270
* FI-4221/4222 Process min-valueSet in a slice  by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/269
* Fi 4210 map v8 requirements by @edeyoung in https://github.com/inferno-framework/us-core-test-kit/pull/267

# 0.11.6
* FI-4176: Update implementation docs by @Jammjammjamm in https://github.com/inferno-framework/us-core-test-kit/pull/259
* FI-4194: Restore FHIRResourceNavigation and PrimitiveType constants by @Jammjammjamm in https://github.com/inferno-framework/us-core-test-kit/pull/261
* FI-3553/4166: Generate US Core v8 by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/219
* Add us core v8.0.0 requirements. by @edeyoung in https://github.com/inferno-framework/us-core-test-kit/pull/262

# 0.11.5
* FI-4064/4068: verifies_requirements annotations by @elsaperelli in https://github.com/inferno-framework/us-core-test-kit/pull/252
* FI-4108: Add Delayed Reference Resource Context by @emichaud998 in https://github.com/inferno-framework/us-core-test-kit/pull/251
* FI-4174: Update filters for validator update by @Jammjammjamm in https://github.com/inferno-framework/us-core-test-kit/pull/257
* FI-4164: Requirements Conversion by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/258

# 0.11.4
* Fix client target patient MRN system by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/249
* Improve Proxied Responses by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/250
* FI-3948 Prefers search with codings from Well-Known code system by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/247
* FI-4125: client suite release polish by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/253
* FI-4173 Apply US Core patches by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/254
* Upgrade inferno core to v0.6.11

# 0.11.3
* US Core Client read/search tests by @holmesie
  in https://github.com/inferno-framework/us-core-test-kit/pull/243
* Add Client Auth framework support by @karlnaden
  in https://github.com/inferno-framework/us-core-test-kit/pull/245
* FI-4061 Avoid purple error when there is no practitioner references by @yunwwang
  in https://github.com/inferno-framework/us-core-test-kit/pull/246

# 0.11.2
* FHIR-3946 Apply ONC Enforcement Discretion issued on March 21, 2025 by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/241

# 0.11.1
* FI-3813: Use core Must Support assertion by @dehall in https://github.com/inferno-framework/us-core-test-kit/pull/239
* FI-3292: Add CI job to verify test generation is up to date by @vanessuniq in https://github.com/inferno-framework/us-core-test-kit/pull/237
* FI-3823 Fix Granular Read Test fails when server returns 4xx response without FHIR OperationOutcome payload by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/240

# 0.11.0
* FI-3765: Validation Message Filter Unit Test by @emichaud998 in https://github.com/inferno-framework/us-core-test-kit/pull/233
* FI-3879: Typo and outdated details in Capability Statement Tests by @karlnaden in https://github.com/inferno-framework/us-core-test-kit/pull/235
* FI-3586: Migrate to authinfo by @Jammjammjamm in https://github.com/inferno-framework/us-core-test-kit/pull/228

# 0.10.1
* FI-3471 Minor fixes to docs based on usage by @arscan in https://github.com/inferno-framework/us-core-test-kit/pull/227
* FI-3754 Default suites to use smart v2.0.0 in new metadata by @arscan in https://github.com/inferno-framework/us-core-test-kit/pull/229
* FI-3752: Observation BMI dataAbsentReason Validation Filter by @emichaud998 in https://github.com/inferno-framework/us-core-test-kit/pull/230
* Remove USCoreTestKit::SearchTest#fetch_all_bundled_resources by @Shaumik-Ashraf in https://github.com/inferno-framework/us-core-test-kit/pull/231

# 0.10.0
* FI 3561 US Core Documentation by @arscan in https://github.com/inferno-framework/us-core-test-kit/pull/218
* Fix link in the README. by @arscan in https://github.com/inferno-framework/us-core-test-kit/pull/220
* Docs update; broken links. by @arscan in https://github.com/inferno-framework/us-core-test-kit/pull/221
* FI-3642 Update docs publishing workflow to US Core test kit by @arscan in https://github.com/inferno-framework/us-core-test-kit/pull/223
* Additional US Core Docs update by @arscan in https://github.com/inferno-framework/us-core-test-kit/pull/224
* FI-3724 migrate changes by @Shaumik-Ashraf in https://github.com/inferno-framework/us-core-test-kit/pull/225
  + FI-3663: Update the Reference Resolution test to use the updated resource_is_valid? method for resource validation without persisting messages by @vanessuniq
  + FI-3648: Add Metadata and Conform to Platform Deployment Spec by @Shaumik-Ashraf

# 0.9.3
* FI-3133 Fix test name typo for granular scope tests. by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/209
* Improve README.md content and links by @arscan in https://github.com/inferno-framework/us-core-test-kit/pull/216
* FI-3430 Sort SMART ALL Lauch Scopes by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/215
* FI-3524 Update inferno_core dependency to v0.5.1 by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/215

# 0.9.2
* FI-3474 Add check if Reference.reference is empty before processing by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/212
* FI-3486 Add validation message filter for US Core 6 Observation Smoking Status effectivePeriod.start
  by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/213

# 0.9.1
* FI-3445 Add media and media.link back to US Core v7 DiagnosticReport must support by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/210

# 0.9.0
* FI-3079 Combine Test Suite's general filter and version specific filter by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/202
* FI-3354 Remove duplicate id in US Core Test Kit by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/204
* FI-3267: Integrate US Core Test Kit with smart-app-launch-test-kit v0.4.5 by @emichaud998 in
  https://github.com/inferno-framework/us-core-test-kit/pull/205
* FI-3392: Integrate US Core Test Kit with smart-app-launch-test-kit v0.4.6 by @emichaud998 in
  https://github.com/inferno-framework/us-core-test-kit/pull/206
* FI-3421 Remove media and media.link from DiagnosticReport's MustSupport list by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/208

# 0.8.2
* FI-3060 Add MustSuport choice for Observation.effective[x] by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/199
* FI-3059 MustSupport Choice between Practitioner.address and PractitionerRole
  by @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/198

# 0.8.1
* FI-3508 Retrieve primitive value from navigation result by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/194
* FI-3042 Don't Include OperationOutcomes when Checking Granular Scope Search
  Results by @360dgries in
  https://github.com/inferno-framework/us-core-test-kit/pull/195
* FI-3039 Add Support for Separately Returned Granular Scopes by @360dgries in
  https://github.com/inferno-framework/us-core-test-kit/pull/196

# 0.8.0
* FI-2792 Add US Core Test Suite for US Core IG v7.0.0
* FI-2959 Add code system check to MustSupport test on requiredBinding slice
* FI-2955 Include code system when checking for resources to read
* FI-2957 Support optional granular searches
* FI-2979 Update filter for provenance-1 error

# 0.7.2
* FI-2497 Handle instantiate and supportedProfile with version by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/185

# 0.7.1
* FI-2455 granular scope read tests by @360dgries in
  https://github.com/inferno-framework/us-core-test-kit/pull/170
* FI-2790 Fix error caused by agent.who is nil by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/179
* FI-2762 Add PrimitiveType class by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/176
* FI-2749 Screen Assessment by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/175
* FI-2429: Additional changes for HL7 validator wrapper transition by @dehall in
  https://github.com/inferno-framework/us-core-test-kit/pull/178
* Dependency Updates 2024-06-05 by @Jammjammjamm in
  https://github.com/inferno-framework/us-core-test-kit/pull/180


# 0.7.0
* Dependency Updates 2024-04-05 by @Jammjammjamm in
  https://github.com/inferno-framework/us-core-test-kit/pull/165
* FI-2673 Add Primitive Extension handling by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/166
* FI-2687 Skip find search values from primitive extension by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/167
* FI-2683: Update US Core 6 Granular Scope Tests by @Jammjammjamm in
  https://github.com/inferno-framework/us-core-test-kit/pull/169
* FI-2517: Migrate to HL7 validator wrapper by @dehall in
  https://github.com/inferno-framework/us-core-test-kit/pull/168
* Use default validator env var by @dehall in
  https://github.com/inferno-framework/us-core-test-kit/pull/173
* FI-2171 Remove Practitioner from SEARCHABLE_DELAYED_RESOURCES by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/172
* FI-2456: Verify granular scopes by @Jammjammjamm in
  https://github.com/inferno-framework/us-core-test-kit/pull/171

# 0.6.5
* Dependency Updates 2024-03-19 by @Jammjammjamm in
  https://github.com/inferno-framework/us-core-test-kit/pull/162
* Fix homepage url on RubyGems by @Shaumik-Ashraf in
  https://github.com/inferno-framework/us-core-test-kit/pull/161
* FI-2425: Ignore validator error for L/min unit on Pulse Ox profile by @dehall in
  https://github.com/inferno-framework/us-core-test-kit/pull/160
* FI-2611 Fix MustSupport issue on Coverage.identifier:membershipid.type by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/163

# 0.6.4
* fix exclude_search_tests by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/155
* Add missing require by @Jammjammjamm in
  https://github.com/inferno-framework/us-core-test-kit/pull/154
* FI-2481 Add PractitionerRole by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/156
* FI-2534 Fix US Core MS Support for Patient's previous name and previous
  address by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/157
* FI-2494 POST capability added to granular scopes by @360dgries in
  https://github.com/inferno-framework/us-core-test-kit/pull/158

# 0.6.3
* FI-2370: Add SMART App Launch by @emichaud998 in
  https://github.com/inferno-framework/us-core-test-kit/pull/146
* FI-2395: Data rights legend by @bmath10 in
  https://github.com/inferno-framework/us-core-test-kit/pull/147
* Fi 2331 Create US Core 7.0.0-ballot test suite by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/142
* Add INFERNO_HOST to .env files by @360dgries in
  https://github.com/inferno-framework/us-core-test-kit/pull/151
* FI-2371: Add granular scopes tests by @Jammjammjamm in
  https://github.com/inferno-framework/us-core-test-kit/pull/148
* FI-2231 Add searches for Practitioner test by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/149
* FI-2371: Add additional granular scope by @Jammjammjamm in
  https://github.com/inferno-framework/us-core-test-kit/pull/152


# 0.6.2

* FHIR-2327: Restore component.dataAbsentReason MS for BloodPressure profile by
  @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/141
* FI-2313: MS Slice Subelement Support by @360dgries in
  https://github.com/inferno-framework/us-core-test-kit/pull/140
* FI-2348: Add guard for fixed values on slice discriminators by @360dgries in
  https://github.com/inferno-framework/us-core-test-kit/pull/143
* FI-2316: Label Reference target profile as MustSupport as there is only one by
  @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/139

# 0.6.1

* Fix broken link to US Core 6.1.0 IG by @Justin-Ramm in
  https://github.com/inferno-framework/us-core-test-kit/pull/130
* FI-2212 Fix _include search for MedicationDispense by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/132
* FI-2163 Update CapabilityStatement Test 1.05 for supported profile by
  @yunwwang in https://github.com/inferno-framework/us-core-test-kit/pull/133
* FI-2240 Fix non-root deployment on US Core by @arscan in
  https://github.com/inferno-framework/us-core-test-kit/pull/134
* FI-2240 Compare references in Medication include test result by @yunwwang in
  https://github.com/inferno-framework/us-core-test-kit/pull/135
* FI-2104: Remove resource list by @Jammjammjamm in
  https://github.com/inferno-framework/us-core-test-kit/pull/136
* FI-2268 Merge reference_test_spec and reference_resolution_test_spec by
  @360dgries in https://github.com/inferno-framework/us-core-test-kit/pull/137

# 0.6.0

* Add test suite for US Core 6.1.0
* Remove test suite for US Core 6.0.0

# 0.5.0

* Add test suite for US Core 6.0.0.

# 0.4.7

* Updated Patient MustSupport tests for previous name and address. See #114 for
  details.
* Fix a bug which prevented the tests from finding search parameter values in
  extensions, which is needed for searching Conditions by asserted date in US
  Core 5.

# 0.4.6

* Fix the `ServiceRequest.category` ValueSet expansion for US Core 5.
* Remove tests for Device UDI-PI presence from US Core 4 & 5.
* Fix a bug in US Core 4 and 5 which removed
  `MedicationRequest.reportedReference` from the list of Must Support
  references.

# 0.4.5

* Update the validator message filter for SMART extensions to support a new
  validator version.
* Update the profile support test to no longer issue warnings based on which
  profiles are supported, and to allow a list of resources which must be
  supported.

# 0.4.4

* Update the title and description of Must Support tests.
* Update the reference resolution tests to track which profiles a reference was
  validated against so that those references don't need to be validated multiple
  times against the same profile.

# 0.4.3

* Fix status values not being included in metadata for fields whose exact name
  isn't `status` (e.g. `clinicalStatus`) (#98).

# 0.4.2

* Update to support new development workflow (#92).
* Remove unneeded search values from metadata (#91).
* Remove optional patternCodeableConcept values from search definition metadata
  to avoid retrieving resources which conform to a different profile than the
  one being tested (#93).
* Add a description to the generated suites (#89).
* Update to handle mandatory slices with required bindings in US Core 5 (#94).
* Update US Core 5 Provenance tests to handle broken provenance-1 constraint
  (#95).

# 0.4.1

* Fix a bug which prevented slices by binding from being correctly identified in
  MustSupport tests (only affects US Core 5) (#88).
* Remove DocumentReference.custodian from the MustSupport test in US Core 3.1.1
  (#84).

# 0.4.0

* Update to a new version of inferno_core based on Ruby 3 (#83).
* Fix a bug caused by escaped commas in search parameters (#85).
* Add support for `fhir_validator_wrapper` version 2.2.0 (#86).

# 0.3.2

* Fix MustSupport requirements for representing a Patient's previous name in US
  Core 4 & 5.
* Fix date comparator searches to account for server time zones.

# 0.3.1

* Fix a typo when no resources are found.
* Prevent validation errors from appearing on reference resolution tests.
* Add optional group for QuestionnaireResponse in US Core 5.
* Fix a nil-safety issue in reference resolution tests.
* Remove QuestionnaireResponse from the list of Must Support target profiles for
  US Core Observation Survey and US Core SDOH Assessment (US Core 5).
* Fix a bug which incorrectly marked SmokingStatus searches by patient +
  category + date as optional (US Core 4 & 5).

# 0.3.0

* Add US Core v5.0.1 tests.

# 0.2.5

* Include the profile version in validation calls so a single validator instance
  can be used for multiple US Core versions.
* Fix a bug where incorrect resources were being checked in searches with
  comparators.
* Remove USCDI-only label from subfields of Patient.telecom and
  Patient.communication (US Core 4+).
* Add Must Support test for dateTime slices (US Core 5+).

# 0.2.4

* Add info message when resource with an unexpected type is included in the
  Bundle response to a search.
* Update validation message filters.

# 0.2.3

* Update testing logic for Patient's previous name MustSupport test.
* Separate USCDI requirements into 'Additional USCDI requirements' section.
* Fix logic in search test when generating search values for Encounter status search.
* Add logic for increased date and time precision in date search tests.
* Remove validation of resource types returned in the Bundles returned by search requests.
* Allow search value extraction from array element when first item is DAR extension.
* Remove US Core Organization Profile from must support checking of Provenance.agent.who.
* Improve search value generation by extracting values from one resource, if possible.
* Alter device search to filter returned resources by Device Type Code input.

# 0.2.2

* Omit medication resource validation if no medication resources provided.
* Fix failure when Clinical Note Reference test finds non-matched reference.
* Update Clinical Note Type test to not save attachment without url and filter DiagnosticReport with required categories only.

# 0.2.1

* Update reference resolution test descriptions in groups to describe the new
  behavior from v0.2.0.
* Remove reference resolution tests for resources with no Must Support
  references.

# 0.2.0

* Add US Core v4.0.0 tests.
* Modify reference resolution tests to only check Must Support references.
* Update reference resolution test to store requests.
* Fix string interpolation in reference search checks.
* Fix error message in read tests when id does not match.

# 0.1.1

* Add .yml files to published gem.
# 0.1.0

* Initial public release.
