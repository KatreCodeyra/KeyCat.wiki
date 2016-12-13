1. Go to https://bigquery.cloud.google.com/results/curious-ellipse-152410:bquijob_2b1c67b7_158f7bbc3b0
2. Make this query:
`SELECT
     file.project,
     file.version,
     COUNT(*) as total_downloads,
     SUM(CASE WHEN REGEXP_EXTRACT(details.python, r"^([^\.]+\.[^\.]+)") = "2.6" THEN 1 ELSE 0 END) as py26_downloads,
     SUM(CASE WHEN REGEXP_EXTRACT(details.python, r"^([^\.]+\.[^\.]+)") = "2.7" THEN 1 ELSE 0 END) as py27_downloads,
     SUM(CASE WHEN REGEXP_EXTRACT(details.python, r"^([^\.]+)\.[^\.]+") = "3" THEN 1 ELSE 0 END) as py3_downloads,
   FROM
     TABLE_DATE_RANGE(
       [the-psf:pypi.downloads],
       TIMESTAMP("19700101"),
       CURRENT_TIMESTAMP()
     )
   WHERE
     file.project = 'keycat'
   GROUP BY
     file.project, file.version
   ORDER BY
     file.version DESC`
3. Export to docs, create chart, publish
Current stats: https://docs.google.com/spreadsheets/d/1uJXAOAZjym7LqtxpUg96Rwpsv7FuUnf1F18WnT4N8do/pubchart?oid=724347406&format=interactive