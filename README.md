# Summary
Tools for working with and representing data about course reserves at the University of Pennsylvania Libraries.

# Tool descriptions
## instructor-stats.qmd (ready to use)
- Outputs a PDF report for delivery to a course instructor.
- Written in R and Quarto.
- Requires data from two sources, limited to the course codes, dates, etc. you want reported:
  - Metridoc's *leganto-usage-views* report(s), exported to one or more CSV files
  - Alma's reading list *citations* table(s), exported to one or more XLSX files
## list-stats.qmd (early development)
- Outputs a PowerPoint report for presentation within Penn Libraries.
- Written in R and Quarto.
