<div align="center">

# dbt & Analytics Engineering — Course Notes

**A learning reference collecting dbt concepts, SQL/Jinja examples, DuckDB exercises, testing patterns, snapshots, seeds, and documentation notes.**

![dbt](https://img.shields.io/badge/dbt-Analytics%20Engineering-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Modeling-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-Local%20Analytics-FFF000?style=for-the-badge&logo=duckdb&logoColor=111111)

</div>

---

## About these notes

This repository preserves practical notes and examples from a dbt learning track, including model materializations, ref() and source() usage, YAML model properties, tests, generated documentation, seeds, and snapshots.

The notes also include NYC Yellow Taxi / DuckDB examples. They are reference material rather than a complete, runnable dbt project.

## Topics covered

| Topic | Concepts and examples |
| --- | --- |
| dbt project setup | Project configuration, profiles, adapters, and dbt debug |
| Models | SQL models, materializations, CTEs, and ref() |
| Sources | Declaring raw inputs with source() |
| Testing | not_null, uniqueness, relationships, and reusable custom tests |
| Documentation | Model/column descriptions, lineage, dbt docs generate, and local docs serving |
| Seeds | Loading small reference CSVs and defining column types |
| Snapshots | SCD Type 2 concepts, timestamp strategies, and validity periods |
| DuckDB | Local analytical warehouse exercises and Parquet examples |
| NYC Taxi | Example source data, transformations, and analytics engineering practice |

## Suggested reading path

1. Start with project initialization, adapter configuration, and connection checks.
2. Review simple SQL models and the difference between ref() and source().
3. Work through schema YAML, column descriptions, and built-in tests.
4. Study custom tests and model-level validation.
5. Review generated documentation and lineage.
6. Practice seeds and snapshots as separate dbt features.
7. Rebuild the examples in a fresh dbt project using the current versions of the relevant adapter and dbt package.

## Important repository boundary

This repository does not currently contain a complete dbt project skeleton such as a maintained dbt_project.yml, models/, seeds/, snapshots/, or a deployable profile. Examples copied from the notes may need path, package, adapter, and configuration updates before they can be executed.

For hands-on practice, initialize a separate project with the dbt command appropriate to your installed adapter, then move individual examples into the corresponding folders.

## Useful commands

Once working inside a properly initialized dbt project:

| Command | Purpose |
| --- | --- |
| dbt debug | Check the project and connection configuration |
| dbt run | Build selected or configured models |
| dbt test | Execute configured data tests |
| dbt seed | Load CSV seed data |
| dbt snapshot | Run configured snapshots |
| dbt docs generate | Generate the documentation site |
| dbt docs serve | Serve generated documentation locally |

Commands and adapter configuration can differ by dbt version. Check the official documentation for the adapter you actually use.

## Reference material

- [Official dbt documentation](https://docs.getdbt.com/)
- [dbt Labs learning resources](https://learn.getdbt.com/)
- [DuckDB documentation](https://duckdb.org/docs/)

## Attribution

These are personal learning notes based on course exercises and publicly available documentation. Retain attribution and respect the terms of any course materials, datasets, images, or third-party examples included in the repository.
