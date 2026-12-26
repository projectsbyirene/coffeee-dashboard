
<h1 align="center">Coffee Sales Dashboard</h1>

<p align="center">
<i>My first Excel dashboard, exploring coffee sales through interactive charts, filters and data analysis.</i>
</p>

<img src="assets/whimsical_book.png" width="45" align="left">

### THE STORY

Around 2023, after a difficult first year of my engineering degree, with my confidence crushed, I started looking into alternative career paths (I was a tad dramatic). 

The idea of working remotely from anywhere in the world and getting paid to analyse data was admittedly what caught my attention. But what started as a superficial interest gradually turned into a genuine interest in data analysis.

And so, with the help of Mo Chen's YouTube tutorial, I attempted to create my very first Excel dashboard.

---

<h3><img src="assets/Magnifying_glass.png" width="35" align="middle"> &nbsp; BEHIND THE BUILD</h3>

The original dataset contained 1,000 order records across three worksheets: orders, customers and products.

The first challenge was bringing information from these separate worksheets into a single dataset that could be used for analysis.

| Excel Technique | Application |
| --- | --- |
| `XLOOKUP` | Retrieve customer information using customer IDs |
| `INDEX MATCH` | Retrieve product information using product IDs |
| `IF` statements | Handle missing values and convert abbreviated product labels |
| Calculated columns | Calculate sales using quantity and unit price |
| PivotTables | Summarise sales by date, country and customer |
| Report connections | Connect slicers to multiple PivotTables |

Lookup formulas were quite important because not all the information needed for analysis was available in the orders worksheet.

---

<h3><img src="assets/data_analysis.png" width="40" align="middle"> &nbsp; THE DASHBOARD</h3>

<br>

<p align="center">
<img src="assets/dashboard1.JPG" width="650">
</p>


The dashboard shows:

- Coffee sales over time across four coffee types.
- Sales by country.
- The five highest-spending customers.

The timeline and slicers let the information to be filtered by date, roast type, package size and loyalty card status.

1. Download [coffeeOrdersData.xlsx](coffeeOrdersData.xlsx).
2. Open the workbook in Excel.
3. Use the timeline and slicers to interact with the dashboard.

</details>

---

<h3><img src="assets/notepad_and_pencil.png" width="35" align="middle"> &nbsp; LOOKING BACK</h3>

It took me much longer than expected to complete this dashboard, and I was genuinely surprised that I was able to complete it.

Although I had fun building it, I don't think I understood as much as I wanted to. I could follow the instructions, but I couldn't explain why I was doing every single thing.

Nevertheless, it introduced me to what was possible with Excel and gave me something to build on. And looking back on it now I think it gave me a really good foundation for creating dashboards. 

Built with: Microsoft Excel

Credit: Mo Chen — [The ONLY EXCEL PORTFOLIO PROJECT YOU NEED](https://www.youtube.com/watch?v=m13o5aqeCbM).
