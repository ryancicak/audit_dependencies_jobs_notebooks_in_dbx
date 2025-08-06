# audit_dependencies_jobs_notebooks_in_dbx

Audit all Python package dependencies used in Databricks jobs and notebooks.

## Features

- Extracts pip/conda/dbutils dependencies from jobs and notebooks
- Pulls actual installed versions (not just declared ones)
- Checks against latest PyPI releases
- Flags unpinned and outdated packages
- Maps jobs and notebooks to their owners (using API or audit logs, if available)
- Multithreaded for speed
- Outputs results as a DataFrame or writes to a Unity Catalog managed table

## Usage

1. Set `max_jobs` and `max_notebooks` at the top of the script as needed.
2. Run in a Databricks Python notebook with cluster permissions.
3. For large results, save to a Unity Catalog table, e.g.:

```
spark.createDataFrame(audit_df).write.mode("overwrite").saveAsTable("your_catalog.your_schema.dbx_dependency_audit")
```

## Notes

- For full notebook owner mapping, audit logging must be enabled and owner's username should be joined from the `system.access.audit` table (see comments in script).
- Use Databricks secrets (not hardcoded tokens) in production.
- You need permission to list and export all jobs and notebooks.
- Scale `max_jobs`, `max_notebooks`, and thread counts for large environments.
