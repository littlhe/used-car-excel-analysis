# Add this project to your repository

Suggested repository name: `used-car-excel-analysis`

Suggested description: Excel portfolio project analysing 4,340 used-car records with a cleaning audit, interactive dashboard and documented insights.

Suggested topics: `excel`, `data-analysis`, `data-cleaning`, `dashboard`, `portfolio-project`, `used-cars`

## Upload through GitHub

1. Extract the ZIP.
2. Open the extracted `used-car-excel-analysis` folder.
3. In your repository, choose Add file > Upload files.
4. Upload the folder's contents so README.md is at the repository root. Preserve the workbook, reports, assets, data and docs folders.
5. Include `.gitignore` and `.gitattributes` if your file picker hides them.
6. Review the changes and commit with the message `Add used-car Excel analysis portfolio project`.

For a repository that already contains other projects, add the package as a `used-car-excel-analysis` subfolder instead of replacing its root README.

## Use an existing local Git clone

Copy the package into a new `used-car-excel-analysis` subfolder of your clone, then run these commands from the clone root:

```bash
git status --short
git add -- used-car-excel-analysis
git diff --cached --stat
git diff --cached --check
git commit -m "Add used-car Excel analysis portfolio project"
git push
```

Review any already-staged changes before committing; Git includes all staged files in a commit. Use your repository's normal branch and pull-request process. The published project is available at https://github.com/littlhe/used-car-excel-analysis. These instructions also explain how to add a copy to another repository.

## File handling

All files are small enough for ordinary Git storage; this package does not require Git LFS. Office documents are binary: use meaningful commit messages when replacing them and keep README findings in sync. Dataset redistribution terms are not verified; review the data notes before making a public release.
