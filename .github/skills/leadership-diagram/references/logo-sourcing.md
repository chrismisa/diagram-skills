# Service logos

1. Start with a logo supplied for the task or an approved local asset in the workspace. The bundled example includes Prefect, dbt, and Snowflake marks. Reuse them when appropriate for the intended audience. Preserve the mark's proportions and choose a version with sufficient contrast.
2. When a mark is missing, look for the vendor's brand or product assets using the session's available web tools. Fetch can help locate the direct asset link. Use a file-download tool or a permitted terminal download to retrieve the actual SVG or transparent PNG into a local file if the web tool only returns page text or a preview. Check that the file is the right product mark and that the source terms fit the intended distribution. Follow the session's network and tool permissions.
3. If a suitable logo is unavailable, web access is restricted, or the team has no shareable asset, use a simple category icon or initials with the service name and finish the diagram.

For Power BI, start with the [Microsoft Power Platform icon collection](https://learn.microsoft.com/en-us/power-platform/guidance/icons). For Snowflake, vendor logo downloads are under Press Resources in the [Snowflake newsroom](https://www.snowflake.com/en/news/).

## Embedding

- For a trusted local SVG, carry over the original viewBox and the required graphics and definitions. For imports from the web, inspect the file and copy only the needed static geometry, groups, and definitions. Keep scripts, event handlers, foreign objects, and remote references out of the logo. Preserve the gradients and masks the mark uses, and prefix IDs and their local references to avoid collisions between marks.
- If a PNG is the only suitable asset, embed it as a data URI. Keep the exported diagram independent of external URLs and sibling files.
- Record the source URL for any newly imported mark in an SVG metadata element or a source note delivered with the diagram. If adding the mark to the shared skill for offline reuse, keep its provenance and applicable notices with it. A catalog's code license may differ from the terms for the brand mark itself.

## Bundled example sources

- Prefect white mark from the [Prefect brand assets](https://www.prefect.io/brand-assets).
- dbt mark from [Simple Icons v13](https://github.com/simple-icons/simple-icons/blob/13.0.0/icons/dbt.svg). See the [dbt brand guidelines](https://www.getdbt.com/brand-guidelines).
- Snowflake mark from [Simple Icons](https://github.com/simple-icons/simple-icons/blob/develop/icons/snowflake.svg).
