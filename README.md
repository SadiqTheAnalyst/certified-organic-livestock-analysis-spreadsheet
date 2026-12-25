# Certified Organic Livestock Analysis (Spreadsheet)

A spreadsheet analysis of US certified organic livestock for 2008 and 2011, built in Google Sheets. It classifies states into production tiers, tracks tier changes between years, counts and sums mid-sized dairy operations, calculates subsidy figures with lookup functions, and standardises messy certifier data with text and regex functions.

## Dataset

The workbook has three source sheets:

- **State Organic Livestock:** certified organic beef cows, milk cows, other cows, hogs and pigs, and sheep and lambs for 50 states, for 2008 and 2011.
- **Livestock and Subsidies:** national totals, subsidy percentages and average prices per livestock item.
- **Certifiers:** 59 certifying agencies with IDs, headquarters, accreditation dates and producers certified in 2008 and 2011.

## What was done

**1. Climate Zone (SWITCH).** Added a Climate Zone column that maps each region to a climate classification: West to Arid/Semi-Arid, Midwest to Temperate Continental, Northeast to Humid Continental, South to Humid Subtropical, and anything else to Unknown.

**2. Livestock tiers (IFS).** Added Livestock Tier 2008 and Livestock Tier 2011 columns: Tier 1 for 20,000 or more, Tier 2 for 5,000 to 19,999, Tier 3 for 1 to 4,999, and None for 0 or blank.

**3. Mastersheet.** Pulled State, Region, Climate Zone and both tiers into one sheet using cross-sheet references, and added a Tier Change column showing ↑, → or ↓. Text tiers compare alphabetically, so tier order is ranked with MATCH instead of a direct comparison. Conditional formatting colours the arrows green, yellow and red.

**4. Counts and sums (COUNTIFS, SUMIFS).** Counted states with 1,000 to 10,000 milk cows in 2011, then summed those milk cows by climate zone with each zone's share of the total.

**5. Lookups and fixed references (HLOOKUP, VLOOKUP).** Retrieved national totals per livestock type with HLOOKUP, calculated subsidised numbers from the subsidy percentages using absolute references, and calculated subsidised cost by looking up each item's price with VLOOKUP.

**6. Text standardisation and transformation.** Cleaned certifier names with PROPER and TRIM, masked IDs with REGEXREPLACE, flagged Surrendered or Revoked agencies as Inactive, extracted the region from the headquarters text, extracted the accreditation year, and calculated percentage growth in certified producers with IFERROR.

## Key results

- Tier counts for 2008: Tier 1 = 7, Tier 2 = 13, Tier 3 = 23, None = 7.
- Tier counts for 2011: Tier 1 = 8, Tier 2 = 11, Tier 3 = 27, None = 4.
- Tier change between 2008 and 2011: 5 states moved up, 43 stayed the same, 2 moved down.
- 13 states had between 1,000 and 10,000 milk cows in 2011.
- Mid-sized dairy milk cows by climate zone (2011): Temperate Continental 24,752 (57.6%), Arid/Semi-Arid 11,057 (25.7%), Humid Continental 3,650 (8.5%) and Humid Subtropical 3,525 (8.2%), out of 42,984.
- 11 certifiers are flagged Inactive.

## Functions used

SWITCH, IFS, COUNTIFS, SUMIFS, HLOOKUP, VLOOKUP, MATCH, PROPER, TRIM, REGEXREPLACE, REGEXMATCH, REGEXEXTRACT, YEAR, IFERROR, absolute references, conditional formatting.

## Files

- `Organic_Livestock_Analysis.xlsx`: the completed workbook with all formulas.

## Notes

- Subsidised numbers are the certified numbers multiplied by the subsidy percentage, and subsidised cost is the subsidised number multiplied by the item's average price. Subsidised numbers are left unrounded.
- The regex columns calculate in Google Sheets. Older spreadsheet software may not support them.

## Author

Abdulrahim
LinkedIn: [https://www.linkedin.com/in/abdulrahimsadiqabubakar/]
Portfolio: [https://www.datascienceportfol.io/sadiqabdulrahim30]
