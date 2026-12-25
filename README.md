# EdTech Courses Analysis — Power BI Dashboard

An interactive Power BI dashboard analysing online courses by category, sub-category, language, skills, instructor, duration and viewers. The goal was to understand what kind of courses attract the most viewers, so that course planning and promotion decisions can be based on data instead of guesswork.

![EdTech Courses Analysis Dashboard](dashboard-screenshot.png)

## Business Questions Answered

1. Which course type is most common — Course, Specialization or Professional Certificate?
2. Which language are most courses offered in?
3. Which categories and sub-categories attract the most viewers?
4. Which skills appear most often across courses?
5. How do average viewers change with the number of skills a course teaches?
6. How do average viewers change with course duration and the number of subtitle languages?
7. Which instructors have the highest ratings?

## Key Insights

- **Courses dominate the catalogue.** Standalone courses make up the large majority of listings, far ahead of specializations and professional certificates.
- **English is the main language of instruction,** accounting for about 97% of courses. Other languages such as Spanish, Japanese, Chinese, French, Russian and Portuguese form only a small share.
- **Computer Science and Data Science lead the top categories** by users, followed by Information Technology, Language Learning and Personal Development.
- **Data Analysis, Python Programming and Machine Learning** are among the most prominent skills across courses.
- **Courses teaching around 4 skills, and again around 12 skills, show the highest average viewers** — both focused courses and broad, skill-rich courses attract strong audiences.
- Average viewers also rise for courses offering many subtitle languages, suggesting wider language access helps reach.

## Tools & Techniques Used

- **Power BI Desktop** — dashboard design and visuals
- **Power Query** — data cleaning and correct data types (for example, converting "Number of skills" from text to whole number so the axis sorts 0, 2, 3, 4 … in ascending order)
- **DAX** — measures such as average viewers
- **Slicers** — Category and Sub-Category filters for interactive exploration
- Visuals: bar charts, pie chart, word cloud, area charts and a Top 5 categories table

## Files in This Repository

| File | Description |
|---|---|
| `ed_education.pbix` | Power BI report file |
| `dashboard-screenshot.png` | Dashboard preview image |
| `ed_education_analysis.pdf` | Exported dashboard report |
| `Online_Courses_dataset.csv` | Dataset used for the analysis |
| `Project Problem Statement.pdf` | Business questions for the project |
| `README.md` | This file |

## How to Use

1. Download `ed_education.pbix` and open it in Power BI Desktop.
2. Use the **Category** and **Sub-Category** slicers to filter the dashboard.
3. Hover over any visual to see exact values.

## Data Source

Dataset source: Kaggle (online courses dataset, used for learning and portfolio purposes).

## Author

**Mukul** — Data Analyst & Corporate Trainer
Skills: Power BI, DAX, Power Query, SQL, Python, Advanced Excel, MIS Reporting
LinkedIn: https://www.linkedin.com/in/mukul-singh-59b167149
