# User Experience

When a user, such as an open source project manager, wants to view information about repositories, they will set up the Augur app according to the instructions on the project's repo. When accessing the Augur page, they will select the project/repository that they want metrics for. The corresponding repository metrics will appear. This includes graphs already present in the Augur app. If a user wants to know the exact numbers corresponding to data points on the graphs, the user will hover their cursor over the data point, and the numeric value will appear as a tooltip. In order to view the "Lines of Code : Number of Commits" ratio, the user will scroll to the bottom of the page. They will be able to view ratios for the past week, month, and year based on the lines of code added, deleted, net lines changed (additions - deletions), and total lines changed (additions + deletions).  In addition, at the bottom of the page, the user can see the number of clones of the repository in terms of total and unique (number of users that have cloned). This clone data will only be available if the GitHub API key provided by the user has push access to the repository being examined.

# Files (Modified and Added)

- augur-group10/frontend/app/AugurAPI.js
- augur-group10/frontend/app/components/GitCard.vue
- augur-group10/frontend/app/components/charts/ClonesChart.vue
- augur-group10/frontend/app/components/charts/CommitLinesPerCommitRatioChart.vue
- augur-group10/frontend/app/components/charts/GroupedBarChart.vue
- augur-group10/frontend/app/components/charts/HorizontalBarChart.vue
- augur-group10/frontend/app/components/charts/NormalizedStackedBarChart.vue
- augur-group10/frontend/app/components/charts/OneDimensionalStackedBarChart.vue
- augur-group10/frontend/app/components/charts/TickChart.vue
- augur-group10/frontend/app/components/charts/TimeIntervalBarChart.vue
- augur-group10/frontend/public/app.js
- augur-group10/frontend/public/app.js.map
- augur-group10/augur/datasources/githubapi/githubapi.py
- augur-group10/augur/datasources/githubapi/routes.py