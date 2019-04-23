# Sprint 2 Progress

Use Case 1:

Use Case 2:

Use Case 3:

# Group 10 Design Document (Updated)

## Deployment Environment

[Link to Group 10's deployment environment](http://group10.tk:3333)

## System Architecture Diagram 

![Architecture Diagram Sprint 2](https://drive.google.com/uc?export=view&id=1acpGmfKdulJXkvgLWpo7V3Zr2AJ_Ef9v)

The front end uses Vue.js. It has different files in the components folder that it loads into the template.

## Functional Requirements

### 1. Add metric for “number of clones”
	- System should get number of clones from GitHub API
	- User should see number of clones on Augur page
### 2. Add metric for ratio between commits & lines of code per commit
	- System should get number of commits from GitHub API
	- System should get lines of code per commit from GitHub API
	- System should calculate ratio between commits and lines of code per commit
	- User should be able to see ratio on Augur page
		- User should be able to select between week, month, and year
### 3. Add numeric ‘tooltip’ to graphs
	- User should be able to hover over data point to get numeric value
	- System should make numeric values available to frontend

## Database Design

### ERDs

#### GHTorrent_Minimal:
![GHTorrent ERD](https://drive.google.com/uc?export=view&id=1963141CzqajkzEs2oHanCceGIZuWE2kD)

#### Git_Minimal:
![Git ERD](https://drive.google.com/uc?export=view&id=1wH1PyGReQ0LmuXT_vtrwkNfBZuedpPFD)

### DDL 

```SQL

-- GIT MINIMAL TABLE --

CREATE TABLE `repo_weekly_cache` (
  `repos_id` int(10) unsigned NOT NULL,
  `email` varchar(128) COLLATE utf8mb4_unicode_ci NOT NULL,
  `affiliation` varchar(128) COLLATE utf8mb4_unicode_ci DEFAULT 'NULL',
  `week` tinyint(3) unsigned NOT NULL,
  `year` smallint(5) unsigned NOT NULL,
  `added` bigint(20) unsigned NOT NULL,
  `removed` bigint(20) unsigned NOT NULL,
  `whitespace` bigint(20) unsigned NOT NULL,
  `files` bigint(20) unsigned NOT NULL,
  `patches` bigint(20) unsigned NOT NULL,
  KEY `repos_id,year,affiliation` (`repos_id`,`year`,`affiliation`),
  KEY `repos_id,year,email` (`repos_id`,`year`,`email`),
  KEY `repos_id,affiliation` (`repos_id`,`affiliation`),
  KEY `repos_id,email` (`repos_id`,`email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci ROW_FORMAT=DYNAMIC;
    
CREATE TABLE `repo_monthly_cache` (
  `repos_id` int(10) unsigned NOT NULL,
  `email` varchar(128) COLLATE utf8mb4_unicode_ci NOT NULL,
  `affiliation` varchar(128) COLLATE utf8mb4_unicode_ci DEFAULT 'NULL',
  `month` tinyint(3) unsigned NOT NULL,
  `year` smallint(5) unsigned NOT NULL,
  `added` bigint(20) unsigned NOT NULL,
  `removed` bigint(20) unsigned NOT NULL,
  `whitespace` bigint(20) unsigned NOT NULL,
  `files` bigint(20) unsigned NOT NULL,
  `patches` bigint(20) unsigned NOT NULL,
  KEY `repos_id,year,affiliation` (`repos_id`,`year`,`affiliation`),
  KEY `repos_id,year,email` (`repos_id`,`year`,`email`),
  KEY `repos_id,affiliation` (`repos_id`,`affiliation`),
  KEY `repos_id,email` (`repos_id`,`email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci ROW_FORMAT=DYNAMIC;

CREATE TABLE `repo_annual_cache` (
  `repos_id` int(10) unsigned NOT NULL,
  `email` varchar(128) COLLATE utf8mb4_unicode_ci NOT NULL,
  `affiliation` varchar(128) COLLATE utf8mb4_unicode_ci DEFAULT 'NULL',
  `year` smallint(5) unsigned NOT NULL,
  `added` bigint(20) unsigned NOT NULL,
  `removed` bigint(20) unsigned NOT NULL,
  `whitespace` bigint(20) unsigned NOT NULL,
  `files` bigint(20) unsigned NOT NULL,
  `patches` bigint(20) unsigned NOT NULL,
  KEY `repos_id,affiliation` (`repos_id`,`affiliation`),
  KEY `repos_id,email` (`repos_id`,`email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci ROW_FORMAT=DYNAMIC;

CREATE TABLE `repos` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `projects_id` int(10) unsigned NOT NULL,
  `git` varchar(256) COLLATE utf8mb4_unicode_ci NOT NULL,
  `path` varchar(256) COLLATE utf8mb4_unicode_ci DEFAULT 'NULL',
  `name` varchar(256) COLLATE utf8mb4_unicode_ci DEFAULT 'NULL',
  `added` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `status` varchar(32) COLLATE utf8mb4_unicode_ci NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=108 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci ROW_FORMAT=DYNAMIC;


-- GHTORRENT MINIMAL TABLE --

CREATE TABLE `commits` (
`id` int(11) NOT NULL AUTO_INCREMENT,
`sha` varchar(40) DEFAULT NULL,
`author_id` int(11) DEFAULT NULL,
`committer_id` int(11) DEFAULT NULL,
`project_id` int(11) DEFAULT NULL,
`created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
PRIMARY KEY (`id`),
UNIQUE KEY `sha` (`sha`) USING BTREE,
KEY `commits_ibfk_1` (`author_id`) USING BTREE,
KEY `commits_ibfk_2` (`committer_id`) USING BTREE,
KEY `commits_ibfk_3` (`project_id`) USING BTREE
) ENGINE=MyISAM AUTO_INCREMENT=1182678117 DEFAULT CHARSET=utf8 ROW_FORMAT=DYNAMIC;
    
CREATE TABLE `projects` (
`id` int(11) NOT NULL AUTO_INCREMENT,
`url` varchar(255) DEFAULT NULL,
`owner_id` int(11) DEFAULT NULL,
`name` varchar(255) NOT NULL,
`description` varchar(255) DEFAULT NULL,
`language` varchar(255) DEFAULT NULL,
`created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
`forked_from` int(11) DEFAULT NULL,
`deleted` tinyint(1) NOT NULL DEFAULT '0',
`updated_at` timestamp NOT NULL DEFAULT '1970-01-01 01:00:01',
PRIMARY KEY (`id`),
KEY `projects_ibfk_1` (`owner_id`) USING BTREE,
KEY `projects_ibfk_2` (`forked_from`) USING BTREE,
KEY `name` (`name`) USING BTREE
) ENGINE=MyISAM AUTO_INCREMENT=114811906 DEFAULT CHARSET=utf8 ROW_FORMAT=DYNAMIC;

```

## Files that are stubbed out in your repository, with comments about the use cases they are connected to.

1. [frontend/app/components/charts/GroupedBarChart.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/charts/GroupedBarChart.vue)
    - Use Case 3: lines 137 & 177
2. [frontend/app/components/charts/TimeIntervalBarChart.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/charts/TimeIntervalBarChart.vue)
    - Use Case 3: lines 137 & 179
3. [frontend/app/components/charts/TickChart.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/charts/TickChart.vue)
    - Use Case 3: line 153
4. [frontend/app/components/charts/NormalizedStackedBarChart.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/charts/NormalizedStackedBarChart.vue)
    - Use Case 3: line 174
5. [frontend/app/components/charts/HorizontalBarChart.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/charts/HorizontalBarChart.vue)
    - Use Case 3: line 178
6. [frontend/app/components/charts/OneDimensionalStackedBarChart.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/charts/OneDimensionalStackedBarChart.vue)
    - Use Case 3: line 164
7. [frontend/app/components/AugurCards.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/AugurCards.vue)
    - Use Case 1
    - Use Case 2
8. [frontend/app/components/CommitsLinesPerCommitRatioCard.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/CommitsLinesPerCommitRatioCard.vue)
    - Use Case 2
9. [frontend/app/components/NumberClonesCard.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/NumberClonesCard.vue)
    - Use Case 1


## List of the files that have been added or changed in Sprint 2

1. [frontend/app/components/GitCard.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/GitCard.vue)
    - Line 72-75 & 90 & 109 for Use case 2
2. [frontend/app/components/AugurCards.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/AugurCards.vue)
    - Line 53 for Use case 2
3. [frontend/app/components/charts/ClonesChart.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/charts/ClonesChart.vue
)
    - Add file for Use case 1
4. [frontend/app/components/charts/CommitLinesPerCommitRatioChart.vue](https://github.com/computationalmystic/augur-group10/blob/master/frontend/app/components/charts/CommitLinesPerCommitRatioChart.vue)
    - Add file for Use case 2
5. [frontend/public/app.js](https://github.com/computationalmystic/augur-group10/blob/master/frontend/public/app.js)
    - Add file for 
6. [frontend/public/app.js.map](https://github.com/computationalmystic/augur-group10/blob/master/frontend/public/app.js.map)
    - Update file


## Unit tests that should be created

### For Use Case 1
1. Normal running: read through the github api to check if webpage shows the right number.
### For Use Case 2
1. Normal running: read through the github api to check if webpage shows the right nubmer.
2. 0 commit: check that if it returns NULL, if some project has 0 commit.
### For Use Case 3
1. Normal running: read through the github api to check if tooltip showed the right number.
2. Big number check: check if the tooltip shows well if the number is very big.
3. Decimal check: check if the tooltip shows normally if the number is a decimal.


## Describe languages need to use 

1. HTML: Brian, Josh
    - Augur page frontend
2. CSS: Brian, Josh
    - Augur page frontend
3. Python: Brian, Josh
    - Augur backend
4. SQL: Brian, Josh
    - Augur database

## Gaps in skills 

1. Javascript: Brian, Josh
    - Vue.js: N/A. Experience with similar frameworks, but skill gap for Vue.js specifically