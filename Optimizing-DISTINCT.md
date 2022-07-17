Data set `github_events`

`github_events` schema
```sql
SHOW CREATE TABLE github_events

Query id: 6ef25af7-bc17-424f-88fa-83871bab08ea

┌─statement──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ CREATE TABLE default.github_events
(
    `file_time` DateTime,
    `event_type` Enum8('CommitCommentEvent' = 1, 'CreateEvent' = 2, 'DeleteEvent' = 3, 'ForkEvent' = 4, 'GollumEvent' = 5, 'IssueCommentEvent' = 6, 'IssuesEvent' = 7, 'MemberEvent' = 8, 'PublicEvent' = 9, 'PullRequestEvent' = 10, 'PullRequestReviewCommentEvent' = 11, 'PushEvent' = 12, 'ReleaseEvent' = 13, 'SponsorshipEvent' = 14, 'WatchEvent' = 15, 'GistEvent' = 16, 'FollowEvent' = 17, 'DownloadEvent' = 18, 'PullRequestReviewEvent' = 19, 'ForkApplyEvent' = 20, 'Event' = 21, 'TeamAddEvent' = 22),
    `actor_login` LowCardinality(String),
    `repo_name` LowCardinality(String),
    `created_at` DateTime,
    `updated_at` DateTime,
    `action` Enum8('none' = 0, 'created' = 1, 'added' = 2, 'edited' = 3, 'deleted' = 4, 'opened' = 5, 'closed' = 6, 'reopened' = 7, 'assigned' = 8, 'unassigned' = 9, 'labeled' = 10, 'unlabeled' = 11, 'review_requested' = 12, 'review_request_removed' = 13, 'synchronize' = 14, 'started' = 15, 'published' = 16, 'update' = 17, 'create' = 18, 'fork' = 19, 'merged' = 20),
    `comment_id` UInt64,
    `body` String,
    `path` String,
    `position` Int32,
    `line` Int32,
    `ref` LowCardinality(String),
    `ref_type` Enum8('none' = 0, 'branch' = 1, 'tag' = 2, 'repository' = 3, 'unknown' = 4),
    `creator_user_login` LowCardinality(String),
    `number` UInt32,
    `title` String,
    `labels` Array(LowCardinality(String)),
    `state` Enum8('none' = 0, 'open' = 1, 'closed' = 2),
    `locked` UInt8,
    `assignee` LowCardinality(String),
    `assignees` Array(LowCardinality(String)),
    `comments` UInt32,
    `author_association` Enum8('NONE' = 0, 'CONTRIBUTOR' = 1, 'OWNER' = 2, 'COLLABORATOR' = 3, 'MEMBER' = 4, 'MANNEQUIN' = 5),
    `closed_at` DateTime,
    `merged_at` DateTime,
    `merge_commit_sha` String,
    `requested_reviewers` Array(LowCardinality(String)),
    `requested_teams` Array(LowCardinality(String)),
    `head_ref` LowCardinality(String),
    `head_sha` String,
    `base_ref` LowCardinality(String),
    `base_sha` String,
    `merged` UInt8,
    `mergeable` UInt8,
    `rebaseable` UInt8,
    `mergeable_state` Enum8('unknown' = 0, 'dirty' = 1, 'clean' = 2, 'unstable' = 3, 'draft' = 4),
    `merged_by` LowCardinality(String),
    `review_comments` UInt32,
    `maintainer_can_modify` UInt8,
    `commits` UInt32,
    `additions` UInt32,
    `deletions` UInt32,
    `changed_files` UInt32,
    `diff_hunk` String,
    `original_position` UInt32,
    `commit_id` String,
    `original_commit_id` String,
    `push_size` UInt32,
    `push_distinct_size` UInt32,
    `member_login` LowCardinality(String),
    `release_tag_name` String,
    `release_name` String,
    `review_state` Enum8('none' = 0, 'approved' = 1, 'changes_requested' = 2, 'commented' = 3, 'dismissed' = 4, 'pending' = 5)
)
ENGINE = MergeTree
ORDER BY (event_type, repo_name, created_at)
SETTINGS index_granularity = 8192 │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

Aproximate cardinality (event_type, repo_name)
```sql
SELECT uniq(event_type, repo_name)
FROM github_events

Query id: bd8cd7c2-0f91-4174-bf06-8f5605faec86

┌─uniq(event_type, repo_name)─┐
│                   331312216 │
└─────────────────────────────┘

1 row in set. Elapsed: 22.168 sec. Processed 4.02 billion rows, 38.35 GB (181.17 million rows/s., 1.73 GB/s.)
```

Aproximate cardinality (event_type, repo_name, created_at)
```sql
SELECT uniq(event_type, repo_name, created_at)
FROM github_events

Query id: e5b5a9cf-f1df-4441-9f79-e274a949dbbd

┌─uniq(event_type, repo_name, created_at)─┐
│                              3076069820 │
└─────────────────────────────────────────┘

1 row in set. Elapsed: 35.431 sec. Processed 4.02 billion rows, 53.87 GB (113.36 million rows/s., 1.52 GB/s.)
```
### Distinct in order w/o read in order (`17.23 GB RAM`)
```sql
EXPLAIN PIPELINE
SELECT DISTINCT
    event_type,
    repo_name
FROM github_events

Query id: b9e4d952-7d18-4beb-a82e-4660aafcb319

┌─explain─────────────────────────────────┐
│ (Expression)                            │
│ ExpressionTransform                     │
│   (Distinct)                            │
│   DistinctTransform                     │
│     Resize 16 → 1                       │
│       (Distinct)                        │
│       DistinctSortedChunkTransform × 16 │
│         (Expression)                    │
│         ExpressionTransform × 16        │
│           (ReadFromMergeTree)           │
│           MergeTreeThread × 16 0 → 1    │
└─────────────────────────────────────────┘
```
```sql
SELECT DISTINCT
    event_type,
    repo_name
FROM github_events
FORMAT `Null`

Query id: 7e8afcb4-3cdf-436b-a8ca-735b5ee65353

Ok.

0 rows in set. Elapsed: 150.402 sec. Processed 4.02 billion rows, 38.35 GB (26.70 million rows/s., 254.95 MB/s.)
```

### Distinct in order (`13 GB RAM`):
```sql
EXPLAIN PIPELINE
SELECT DISTINCT
    event_type,
    repo_name
FROM github_events
ORDER BY
    event_type ASC,
    repo_name ASC

Query id: a7849b71-b47a-4169-9df3-a5ee4998bb86

┌─explain─────────────────────────────────┐
│ (Expression)                            │
│ ExpressionTransform                     │
│   (Distinct)                            │
│   DistinctSortedTransform               │
│     (Sorting)                           │
│     MergingSortedTransform 28 → 1       │
│       (Distinct)                        │
│       DistinctSortedChunkTransform × 28 │
│         (Expression)                    │
│         ExpressionTransform × 28        │
│           (ReadFromMergeTree)           │
│           MergeTreeInOrder × 28 0 → 1   │
└─────────────────────────────────────────┘
```
```sql
SELECT DISTINCT
    event_type,
    repo_name
FROM github_events
ORDER BY
    event_type ASC,
    repo_name ASC
FORMAT `Null`

Query id: 7c13a6ca-23ef-4422-8a71-e907b242d2da

Ok.

0 rows in set. Elapsed: 370.207 sec. Processed 4.02 billion rows, 33.56 GB (10.85 million rows/s., 90.65 MB/s.)
```
### Ordinary DISTINCT with read in order (`41.2 GB RAM`)
```sql
EXPLAIN PIPELINE
SELECT DISTINCT
    event_type,
    repo_name
FROM github_events
ORDER BY
    event_type ASC,
    repo_name ASC

Query id: 05df4cb6-e518-4312-a203-74f05abb7d27

┌─explain───────────────────────────────┐
│ (Expression)                          │
│ ExpressionTransform                   │
│   (Distinct)                          │
│   DistinctTransform                   │
│     (Sorting)                         │
│     MergingSortedTransform 28 → 1     │
│       (Distinct)                      │
│       DistinctTransform × 28          │
│         (Expression)                  │
│         ExpressionTransform × 28      │
│           (ReadFromMergeTree)         │
│           MergeTreeInOrder × 28 0 → 1 │
└───────────────────────────────────────┘
```
```sql
SELECT DISTINCT
    event_type,
    repo_name
FROM github_events
ORDER BY
    event_type ASC,
    repo_name ASC
FORMAT `Null`

Query id: 52b4370f-aa31-453a-b353-c5a9baa97fa2

Ok.

0 rows in set. Elapsed: 300.012 sec. Processed 4.02 billion rows, 33.56 GB (13.39 million rows/s., 111.86 MB/s.)
```
### Ordinary DISTINCT (`40.85 GB RAM`)
```sql
EXPLAIN PIPELINE
SELECT DISTINCT
    event_type,
    repo_name
FROM github_events

Query id: 20053a0b-4d38-43a7-a3d5-2e7562cfed07

┌─explain──────────────────────────────┐
│ (Expression)                         │
│ ExpressionTransform                  │
│   (Distinct)                         │
│   DistinctTransform                  │
│     Resize 16 → 1                    │
│       (Distinct)                     │
│       DistinctTransform × 16         │
│         (Expression)                 │
│         ExpressionTransform × 16     │
│           (ReadFromMergeTree)        │
│           MergeTreeThread × 16 0 → 1 │
└──────────────────────────────────────┘

11 rows in set. Elapsed: 0.009 sec.
```
```sql
SELECT DISTINCT
    event_type,
    repo_name
FROM github_events
FORMAT `Null`

Query id: 7d557c01-84be-4eb0-9ba6-322534da4580

Ok.

0 rows in set. Elapsed: 157.341 sec. Processed 4.02 billion rows, 38.35 GB (25.53 million rows/s., 243.71 MB/s.)
```