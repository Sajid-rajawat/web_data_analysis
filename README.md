Website Performance Analysis
This project provides a comprehensive analysis of web traffic performance. It uses Python's data science stack to extract actionable insights from raw server logs, helping to understand user engagement patterns and optimize platform performance.

Project Overview
The analysis processes over 3,180 web server logs to compare the performance of different traffic channels (Direct vs. Organic Social). The goal is to identify peak engagement windows, analyze user behavior patterns, and uncover actionable insights for platform optimization.

Key Insights
The Peak Engagement Zone: Data analysis shows that 11:00 PM is the platform's most active hour, with the highest volume of engaged interactions.

The 6:00 PM Bottleneck: Although 6:00 PM sees the highest traffic volume (256 concurrent sessions), it also suffers from a 51.2% bounce rate, highlighting a critical area for UX improvement.

Channel Quality: While Direct traffic drives higher total volume, Organic Social traffic generates more stable and concentrated engagement loops.

Tech Stack
Language: Python 3.x

Libraries:

pandas (Data manipulation & time-series analysis)

numpy (Numerical computation)

matplotlib & seaborn (Data visualization)

Environment: Jupyter Notebook

File Structure
website_performance_analysis.ipynb: The complete analytical pipeline and code.

data_export.csv: The raw dataset used for this analysis.

README.md: Project documentation.

How to Run
Clone this repository: git clone https://github.com/Sajid-rajawat/web_data_analysis.git

Install the necessary dependencies: pip install pandas numpy matplotlib seaborn

Open the .ipynb file in Jupyter Notebook or VS Code.

Ensure the .csv file is in the same directory as the notebook.

Visualizations
The analysis includes time-series plots and heatmaps that visualize user flow, engagement trends, and hourly traffic distribution, providing a clear view of platform performance.
