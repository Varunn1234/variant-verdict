# Variant Verdict — GTIN Grouping Desk

A browser-based tool for reviewing GTIN groups and checking whether products should remain grouped as variants or be separated.

## Features

- Upload one or more Wall-E comparison exports in HTML, HTM, or MHTML format.
- Read GTINs and available product attributes from the export.
- Check consistency across product data, including brand, material, clothing fit, and neck where applicable.
- Review an individual verdict and the reason behind it.
- Filter results by verdict.
- Manually change a verdict and add a note.
- Download the reviewed results as a CSV file.
- Copy GTINs and their final verdicts.
- Switch between light and dark themes.
- Try the built-in demo data without uploading a file.

## Verdict meanings

| Verdict | Meaning | Suggested action |
|---|---|---|
| **Variant** | Products appear to be the same base product and differ on a supported variant attribute. | Keep grouped. |
| **Variant · Data Not Available** | Products appear related, but the variant attribute is missing, unusable, or contradicted by the available data. | Fix or enrich the data before confirming. |
| **Stand Alone** | Products appear to differ in brand, material, function, product identity, or there is nothing to compare against. | Separate from the group. |
| **Not Sure** | Available information is insufficient to identify the product confidently. | Obtain better product data or images and review again. |

## How to use

1. Open `index.html` in a modern web browser, or open the deployed GitHub Pages website.
2. Export the product comparison from Wall-E as an HTML file.
3. Select **Choose files** and upload one or more `.html`, `.htm`, or `.mhtml` exports. You can also drag and drop the files into the upload area.
4. Review the consistency summary and the verdict assigned to each GTIN.
5. Select **Why** to see the checks and explanations behind a verdict.
6. If needed, use the verdict dropdown to override the automated result. Add a note to explain your decision.
7. Use **Download CSV** to export the reviewed results, or **Copy GTIN and verdict** to copy the GTIN/verdict list.
8. Use **New files** to start another review.

## Input requirements

The tool is designed for Wall-E comparison exports. It looks for rows with the `key-row` structure and one cell per GTIN.

The export should include as much of the following as possible:

- GTIN
- Brand
- Product Type
- Product Name
- Variant Attribute Names
- Variant values such as Color, Size, Scent, Flavor, Ink Color, Count Per Pack, Multipack Quantity, Pattern, or Theme
- Product images and descriptions, when available

If the tool reports that no GTIN columns were found, check that you exported the comparison view as HTML and that the file contains the expected GTIN rows.

## Important review notes

- The verdicts are automated suggestions to support review; they are not a replacement for the applicable grouping SOP or human judgment.
- Always inspect the reasons shown for each GTIN and verify uncertain cases against the source data.
- The tool cannot reliably perform visual photo checks. Review product images yourself for issues such as a color-swatch-only main image, multiple products in one image, or images showing a different variation.
- A manual verdict override takes precedence in the exported **Final verdict** column. Add a note where useful.
- A single GTIN cannot be confirmed as a variant because there is no second GTIN to compare against.
- Missing or contradictory attributes may require data correction before a variant decision can be confirmed.

## Privacy

Files are processed locally in your browser by this HTML tool. The page does not upload the selected comparison files to a server.

For safe handling:
- Use the tool only with data you are authorized to access.
- Avoid committing confidential product exports, screenshots, or other sensitive work data to a public GitHub repository.
- The HTML tool can be hosted publicly while keeping your input files on your own computer.

## Deploy with GitHub Pages

1. Create a GitHub repository for the tool.
2. Add the tool HTML file to the repository and name it `index.html`.
3. Add this `README.md` file to the repository.
4. Open the repository's **Settings** → **Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the `/ (root)` folder, then save.
7. Wait for GitHub Pages to publish the site. The website URL will be shown in the Pages settings and usually follows this format:

   `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`

## Project files

- `index.html` — the Variant Verdict application.
- `README.md` — project overview and usage guide.

## Disclaimer

This is an internal productivity aid for GTIN grouping review. Review every recommendation against your current SOP and source evidence before making a final grouping decision.
