# dbt_qualtrics v1.4.1

[PR #42](https://github.com/fivetran/dbt_qualtrics/pull/42) includes the following updates:

## Bug Fix
- Fixes duplicate Research Core contacts in `qualtrics__contact`. When `qualtrics__using_core_contacts` is enabled, a contact on more than one mailing list appeared once per mailing list. The model now has one row per Research Core contact, using the contact's most recently synced record for its attributes and `created_at`. The `mailing_list_ids` and `count_mailing_lists_*` fields still cover all of the contact's mailing lists. XM Directory contacts are unchanged.

## Under the Hood
- Adds a `dbt_utils.unique_combination_of_columns` test on `qualtrics__contact` for `source_relation`, `directory_id` and `contact_id`.
- Adds a second mailing list for a Research Core contact to the `core_contact` seed, so integration tests cover a contact on more than one list.

## Contributors
- [@rahulsjha](https://github.com/rahulsjha) ([PR #40](https://github.com/fivetran/dbt_qualtrics/pull/40))

# dbt_qualtrics v1.4.0

[PR #37](https://github.com/fivetran/dbt_qualtrics/pull/37) includes the following updates:

## Feature Update
- **Breaking change**: Raises the minimum dbt version to 1.10.0.
- Adds `dbt_utils.unique_combination_of_columns` tests to staging and end models. If a test fails, please [open an issue](https://github.com/fivetran/dbt_qualtrics/issues/new/choose).

# dbt_qualtrics v1.3.3

[PR #36](https://github.com/fivetran/dbt_qualtrics/pull/36) includes the following updates:

## Bug Fix
- Fixes `dbt compile` on a new schema for `qualtrics__daily_breakdown`. The model queried `stg_qualtrics__distribution_contact` at compile time, which failed when the table did not exist yet. The model now runs this query only during `dbt run` and `dbt build`.

# dbt_qualtrics v1.3.2

[PR #32](https://github.com/fivetran/dbt_qualtrics/pull/32) includes the following updates:

## Bug Fix
- Fixes the `sub_question_key` join between responses and questions in `qualtrics__response`. A `null` key never matched another `null` key, so responses to questions without sub-questions had `null` `question_*` and `block_*` fields, including `question_type`. The join now treats two `null` keys as a match.
- Adds a fallback to the parent question in `qualtrics__response`. Some responses have no `sub_question_key` even though the question has sub-questions, such as text entry and matrix questions. These responses now take their `question_*` and `block_*` fields from the parent question. The fallback fills any of these fields that the match leaves `null`. This includes a response whose `sub_question_key` matches no question row.

# dbt_qualtrics v1.3.1

[PR #31](https://github.com/fivetran/dbt_qualtrics/pull/31) includes the following updates:

## Feature Updates
- Adds DuckDB as a supported destination.


# dbt_qualtrics v1.3.0

[PR #29](https://github.com/fivetran/dbt_qualtrics/pull/29) includes the following updates:

## Schema/Data Changes (--full-refresh required after upgrading)
**1 total change • 1 possible breaking change**

| Data Model(s) | Change type | Old | New | Notes |
| ------------- | ----------- | --- | --- | ----- |
| All models | `source_relation` column (when using a single qualtrics schema) | Empty string (`''`) | `<database>.<schema>` |  |

## Feature Updates
- Introduces the new (recommended) `qualtrics_sources` variable for more robust union data configuration. The old`qualtrics_union_schemas` and `qualtrics_union_databases` variables will still be supported. See the [README](https://github.com/fivetran/dbt_qualtrics/tree/main#define-database-and-schema-variables) for specific details.

## Under the Hood
- Adds the `fivetran_using_source_casing` variable for case-sensitive destination support. When enabled, downstream transformations respect source casing to ensure consistent results. See the [Additional Configurations](https://github.com/fivetran/dbt_qualtrics/#source-casing-for-case-sensitive-destinations) section of the README for details.
- Introduces `fivetran_utils.partition_by_source_relation` to conditionally include `source_relation` in partition clauses only when multiplesources are configured.
- Removed `qualtrics.qualtrics_union_data` and replaced the references with the standardized `fivetran_utils.union_data` macro.

# dbt_qualtrics v1.2.2

[PR #28](https://github.com/fivetran/dbt_qualtrics/pull/28) includes the following updates:

## Feature Updates
- Disables `qualtrics__contact` if both the `directory_contact` and `core_contact` source tables are disabled.
- Allows `qualtrics__response`, `qualtrics__directory`, and `qualtrics__daily_breakdown` to run without `directory_contact` or `contact_mailing_list_membership` source tables.
  - **dbt Core only:** Leverages the `qualtrics__using_directory_contacts` and `qualtrics__using_contact_mailing_list_memberships` [variables](https://github.com/fivetran/dbt_qualtrics/tree/main#disable-xm-directory-contacts-and-mailing-list-memberships) to enable/disable data from these sources.

# dbt_qualtrics v1.2.2-a1

[PR #28](https://github.com/fivetran/dbt_qualtrics/pull/28) includes the following updates:

## Feature Updates
- Disables `qualtrics__contact` if both the `directory_contact` and `core_contact` source tables are disabled.
- Allows `qualtrics__response`, `qualtrics__directory`, and `qualtrics__daily_breakdown` to run without `directory_contact` or `contact_mailing_list_membership` source tables.
  - **dbt Core only:** Leverages the `qualtrics__using_directory_contacts` and `qualtrics__using_contact_mailing_list_memberships` [variables](https://github.com/fivetran/dbt_qualtrics/tree/main#disable-xm-directory-contacts-and-mailing-list-memberships) to enable/disable data from these sources.

# dbt_qualtrics v1.2.1

[PR #26](https://github.com/fivetran/dbt_qualtrics/pull/26) includes the following updates:

## Bug Fix
- Fixes a Redshift error in `qualtrics__contact`, `qualtrics__survey`, and `qualtrics__distribution` where `percentile_cont` raised a "Non supported data-type in order-by expression" error. Redshift requires float values in `ORDER BY` expressions within `percentile_cont`. The following fields are now cast to float on Redshift before being passed to the percentile calculation:
  - `qualtrics__contact` and `qualtrics__survey`: `duration_in_seconds`, `progress`
  - `qualtrics__distribution`: `time_to_open_in_seconds`, `time_to_start_in_seconds`, `time_to_complete_in_seconds`

## Under the Hood
- Introduces the `qualtrics_percentile` macro to manage Redshift-specific percentile behavior. The macro dispatches to a Redshift implementation that applies the float cast, and delegates to `fivetran_utils.percentile` for all other warehouses.

# dbt_qualtrics v1.2.0

[PR #24](https://github.com/fivetran/dbt_qualtrics/pull/24) includes the following updates:

## Documentation
- Updates README with standardized Fivetran formatting.

## Under the Hood
- In the `quickstart.yml` file:
  - Adds `table_variables` for relevant sources to prevent missing sources from blocking downstream Quickstart models.
  - Adds `supported_vars` for Quickstart UI customization.

# dbt_qualtrics v1.1.1

[PR #23](https://github.com/fivetran/dbt_qualtrics/pull/23) includes the following updates:

## Bug fix
- Increases required DBT version upper limit to v3.0.0 in the project.yml, correcting an earlier error.

# dbt_qualtrics v1.1.0

[PR #22](https://github.com/fivetran/dbt_qualtrics/pull/22) includes the following updates:

## Features
  - Increases the required dbt version upper limit to v3.0.0

# dbt_qualtrics v1.0.1

[PR #19](https://github.com/fivetran/dbt_qualtrics/pull/19) includes the following update:

## Under the Hood
- Fixed integration test configuration by adding missing identifier variables to properly scope qualtrics source table references in the integration tests `dbt_project.yml`.

# dbt_qualtrics v1.0.0

[PR #18](https://github.com/fivetran/dbt_qualtrics/pull/18) includes the following updates:

## Breaking Changes

### Source Package Consolidation
- Removed the dependency on the `fivetran/qualtrics_source` package.
  - All functionality from the source package has been merged into this transformation package for improved maintainability and clarity.
  - If you reference `fivetran/qualtrics_source` in your `packages.yml`, you must remove this dependency to avoid conflicts.
  - Any source overrides referencing the `fivetran/qualtrics_source` package will also need to be removed or updated to reference this package.
  - Update any qualtrics_source-scoped variables to be scoped to only under this package. See the [README](https://github.com/fivetran/dbt_qualtrics/blob/main/README.md) for how to configure the build schema of staging models.
- As part of the consolidation, vars are no longer used to reference staging models, and only sources are represented by vars. Staging models are now referenced directly with `ref()` in downstream models.

### dbt Fusion Compatibility Updates
- Updated package to maintain compatibility with dbt-core versions both before and after v1.10.6, which introduced a breaking change to multi-argument test syntax (e.g., `unique_combination_of_columns`).
- Temporarily removed unsupported tests to avoid errors and ensure smoother upgrades across different dbt-core versions. These tests will be reintroduced once a safe migration path is available.
  - Removed all `dbt_utils.unique_combination_of_columns` tests.
  - Removed all `accepted_values` tests.
  - Moved `loaded_at_field: _fivetran_synced` under the `config:` block in `src_qualtrics.yml`.

# dbt_qualtrics v0.4.0

[PR #14](https://github.com/fivetran/dbt_qualtrics/pull/14) and [PR #15](https://github.com/fivetran/dbt_qualtrics/pull/15) includes the following updates:

## Schema & Data Updates
**2 total changes • 0 possible breaking changes. See [v0.4.0 dbt_qualtrics_source release](https://github.com/fivetran/dbt_qualtrics_source/releases/tag/v0.4.0) release for upstream column addition**

| Data Model | Change Type | Old Name | New Name | Notes |
| --- | --- | --- | --- | --- |
| `qualtrics__response` | New column |  | `response_text` | Captures the free text response associated with the question. |
| `stg_qualtrics__question_response` | New column |  | `response_text` | Captures the free text response associated with the question. |

## Documentation
- Added Quickstart model counts to README. ([#13](https://github.com/fivetran/dbt_qualtrics/pull/13))
- Corrected references to connectors and connections in the README. ([#13](https://github.com/fivetran/dbt_qualtrics/pull/13))

## Under the Hood
- Updated conditions in `.github/workflows/auto-release.yml`.
- Added `.github/workflows/generate-docs.yml`.
- Added `+docs: show: False` to `integration_tests/dbt_project.yml`.
- Migrated `flags` (e.g., `send_anonymous_usage_stats`, `use_colors`) from `sample.profiles.yml` to `integration_tests/dbt_project.yml`.
- Updated `maintainer_pull_request_template.md` with improved checklist.
- Refreshed README tag block:
  - Standardized Quickstart-compatible badge set
  - Left-aligned and positioned below the H1 title.
- Updated `.gitignore` to exclude additional DBT, Python, and system artifacts.

# dbt_qualtrics v0.3.0

[PR #12](https://github.com/fivetran/dbt_qualtrics/pull/12) includes the following updates:

## Under the Hood
- Switched from using `dbt.current_timestamp_backcompat()` to the more up-to-date `dbt.current_timestamp_backcompat()` [macro](https://docs.getdbt.com/reference/dbt-jinja-functions/cross-database-macros#current_timestamp) in the `qualtrics__daily_breakdown` model.
- (Maintainers only) Adds consistency and integrity (row count) tests for each end model.

### [Upstream Under-the-Hood Updates](https://github.com/fivetran/dbt_qualtrics_source/blob/main/CHANGELOG.md) from `qualtrics_source` Package
- Explicitly casts all boolean fields as `{{ dbt.type_boolean() }}`.
- (Affects Redshift only) Creates new `qualtrics_union_data` macro to accommdate Redshift's treatment of empty tables.
  - For each staging model, if the source table is not found in any of your schemas, the package will create a empty table with 0 rows for non-Redshift warehouses and a table with 1 all-`null` row for Redshift destinations.
  - This is necessary as Redshift will ignore explicit data casts when a table is completely empty and materialize every column as a `varchar`. This throws errors in dowstream transformations in the `zendesk` package. The 1 row will ensure that Redshift will respect the package's datatype casts.

# dbt_qualtrics v0.2.0

[PR #8](https://github.com/fivetran/dbt_qualtrics/pull/8) includes the following updates: 

## 🚨 Breaking Changes: Upstream Changes 🚨
- This release includes an update to the upstream dbt_qualtrics_source dependency which includes breaking changes. These breaking changes included **all** staging model timestamps to be cast using the `dbt.type_timestamp()` macro in order to ensure datatype consistency with timestamp fields.
  - For an overview of all breaking changes in the dbt_qualtrics_source data model, please refer to the [respective release notes](https://github.com/fivetran/dbt_qualtrics_source/releases/tag/v0.2.0).

# dbt_qualtrics v0.1.1

[PR #6](https://github.com/fivetran/dbt_qualtrics/pull/6) applies the following changes:

## Bug Fix
- Ensures the date spine in the `qualtrics__daily_breakdown` model always has a non-null start date, especially if you do not have the `distribution_contact` source table whose `min(created_at)` is used to generate the date spine. 
  - If no `distribution_contact` table is present in your Qualtrics connector(s), the minimum date will be set to `2016-01-01`.

## Under the Hood
- Updated the pull request [templates](/.github).
- Included auto-releaser GitHub Actions workflow to automate future releases.

# dbt_qualtrics v0.1.0
This is the initial release of the Qualtrics dbt package!

# 📣 What does this dbt package do?

This package models Qualtrics data from [Fivetran's connector](https://fivetran.com/docs/applications/qualtrics). It uses data in the format described by [this ERD](https://fivetran.com/docs/applications/qualtrics#schemainformation) and builds off the output of our [Qualtrics source package](https://github.com/fivetran/dbt_qualtrics_source).

The main focus of the package is to transform the core object tables into analytics-ready models, including:
- A Response breakdown model which consolidates all survey responses joined with users, questions, and survey details.
- Overview models for Surveys, Contacts, Directories, and Distributions which help to understand the nuances of each and how they affect key survey aggregations.
- A daily breakdown model which provides a high level view of a variety of Qualtrics account metrics at a daily level.
