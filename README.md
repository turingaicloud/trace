# Slurm Cluster Dataset

This dataset contains key Slurm accounting and log files extracted from TACC environment.

## Understanding Trace Data and Actual Jobs

### Introduction to Main Trace Files

- **Job CSV (`tacc_job_table.csv`)**: This file contains high-level information about each job, such as the job’s ID, resource allocations (e.g., CPUs, GPUs), start and end times, job state, and exit codes. It provides an overview of the job’s execution and resource usage.
  
- **Step CSV (`tacc_step_table.csv`)**: This file provides detailed information about each individual job step, including resource usage metrics such as CPU, memory, and disk I/O. Each job step is linked to a job via the `job_db_inx` field and represents specific tasks like the execution of `srun` or the user's script. This file is useful for fine-grained analysis of resource consumption at the step level.

### Relationship Between Jobs and Steps

In TACC, jobs are typically initiated using `srun` to execute the user's script. As a result, each job usually consists of two steps: one representing the `srun` command itself, and the other representing the user’s script. The `srun` step initializes the execution, while the second step corresponds to the execution of the user’s script, such as training a model or running a computational task.

## 🗂️ Files and Field Descriptions

### 1. Job Execution Data

| File | Description |
|------|-------------|
| `tacc_job_table.csv` | All job records (job id, state, submission/start/end times, exit codes, etc.) |
| `tacc_step_table.csv` | Job steps and their execution status (helpful for pinpointing partial failures) |

#### `tacc_job_table.csv` Field Descriptions

| Field | Description |
|-------|-------------|
| `job_db_inx` | Database index for the job record |
| `mod_time` | Last modification time of the record |
| `deleted` | Flag indicating if the record is deleted (0=active, 1=deleted) |
| `account` | Account name the job|
| `array_max_tasks` | Maximum number of tasks in a job array |
| `array_task_pending` | Number of pending array tasks |
| `cpus_req` | Number of CPUs requested for the job |
| `exit_code` | Exit code of the job |
| `job_name` | Name of the job provided by the user |
| `id_assoc` | Association ID (links to user-account relationship) |
| `id_job` | Unique job identifier |
| `id_qos` | Quality of Service ID |
| `id_resv` | Reservation ID |
| `id_wckey` | Workload characterization key ID |
| `id_user` | User ID who submitted the job |
| `id_group` | Group ID associated with the job |
| `kill_requid` | User ID that requested job termination |
| `mem_req` | Memory requested (in MB) |
| `nodelist` | List of nodes allocated to the job |
| `nodes_alloc` | Number of nodes allocated |
| `node_inx` | Node index bitmap |
| `partition` | Partition where the job ran |
| `priority` | Job priority |
| `state` | Job state code (3=running, 4=completed successfully) |
| `timelimit` | Time limit for the job |
| `time_submit` | Time when job was submitted (Unix timestamp) |
| `time_eligible` | Time when job became eligible to run |
| `time_start` | Time when job started execution |
| `time_end` | Time when job completed execution |
| `time_suspended` | Time job was suspended |
| `gres_req` | Generic resources requested (GPUs) |
| `gres_alloc` | Generic resources allocated (GPUs) |
| `gres_used` | Generic resources used (GPUs) |
| `work_dir` | Working directory of the job |
| `tres_alloc` | Trackable resources allocated |
| `tres_req` | Trackable resources requested |

#### `tacc_step_table.csv` Field Descriptions

| Field | Description |
|-------|-------------|
| `job_db_inx` | Database index for the job record |
| `deleted` | Flag indicating if the record is deleted (0=active, 1=deleted) |
| `exit_code` | Exit code of the job step |
| `id_step` | Step ID within the job |
| `kill_requid` | User ID that requested step termination |
| `nodelist` | List of nodes used for this step |
| `nodes_alloc` | Number of nodes allocated to this step |
| `node_inx` | Node index bitmap for this step |
| `state` | State of the job step |
| `step_name` | Name of the job step |
| `task_cnt` | Number of tasks in this step |
| `task_dist` | Task distribution policy |
| `time_start` | Time when step started execution |
| `time_end` | Time when step completed execution |
| `time_suspended` | Time step was suspended |
| `user_sec` | User CPU seconds used |
| `user_usec` | User CPU microseconds |
| `sys_sec` | System CPU seconds used |
| `sys_usec` | System CPU microseconds |
| `max_pages` | Maximum pages used |
| `max_pages_task` | Task ID with maximum pages |
| `max_pages_node` | Node with maximum pages |
| `ave_pages` | Average pages used |
| `max_rss` | Maximum resident set size (KB) |
| `max_rss_task` | Task ID with maximum RSS |
| `max_rss_node` | Node with maximum RSS |
| `ave_rss` | Average RSS used |
| `max_vsize` | Maximum virtual memory size (KB) |
| `max_vsize_task` | Task ID with maximum virtual memory |
| `max_vsize_node` | Node with maximum virtual memory |
| `ave_vsize` | Average virtual memory used |
| `min_cpu` | Minimum CPU time |
| `min_cpu_task` | Task ID with minimum CPU time |
| `min_cpu_node` | Node with minimum CPU time |
| `ave_cpu` | Average CPU time |
| `act_cpufreq` | Actual CPU frequency used (kHz) |
| `consumed_energy` | Energy consumed (joules) |
| `req_cpufreq_min` | Minimum requested CPU frequency |
| `req_cpufreq` | Requested CPU frequency |
| `req_cpufreq_gov` | Requested CPU frequency governor |
| `max_disk_read` | Maximum disk read (MB) |
| `max_disk_read_task` | Task ID with maximum disk read |
| `max_disk_read_node` | Node with maximum disk read |
| `ave_disk_read` | Average disk read |
| `max_disk_write` | Maximum disk write |
| `max_disk_write_task` | Task ID with maximum disk write |
| `max_disk_write_node` | Node with maximum disk write |
| `ave_disk_write` | Average disk write |
| `tres_alloc` | Trackable resources allocated to this step |

### 2. Cluster Metadata

| File | Description |
|------|-------------|
| `tacc_event_table.csv` | Scheduling-related system events (node failures, state transitions, etc.) |
| `tacc_usage_day_table.csv` | Cluster-wide daily resource usage aggregated across all users and associations, used for global usage monitoring and planning |

#### `tacc_event_table.csv` Field Descriptions

| Field | Description |
|-------|-------------|
| `time_start` | Start time of the event (Unix timestamp) |
| `time_end` | End time of the event (Unix timestamp) |
| `node_name` | Name of the node involved in the event |
| `cluster_nodes` | List of cluster nodes affected by the event |
| `reason` | Reason for the event |
| `reason_uid` | User ID associated with the reason |
| `state` | State code of the event |
| `tres` | Trackable resources affected by the event |

#### `tacc_usage_day_table.csv` Field Descriptions

| Field | Description |
|-------|-------------|
| `creation_time` | Time when the record was created (Unix timestamp) |
| `mod_time` | Last modification time of the record (Unix timestamp) |
| `deleted` | Flag indicating if the record is deleted (0=active, 1=deleted) |
| `id_tres` | Trackable resource ID |
| `time_start` | Start time of the accounting period (Unix timestamp) |
| `count` | Count of resources in the system |
| `alloc_secs` | Total number of CPU-seconds allocated |
| `down_secs` | Total number of seconds resources were down |
| `pdown_secs` | Total number of seconds resources were partially down |
| `idle_secs` | Total number of seconds resources were idle |
| `resv_secs` | Total number of seconds resources were reserved |
| `over_secs` | Total number of seconds resources were overallocated |

### 3. User Data

| File | Description |
|------|-------------|
| `tacc_assoc_table.csv` | Association mappings between users, accounts, partitions, and QoS — used to enforce access control and scheduling policies |
| `tacc_assoc_usage_day_table.csv` | Daily resource usage statistics for each user-account association (e.g., CPU time, memory usage, number of jobs) |

#### `tacc_assoc_table.csv` Field Descriptions

| Field | Description |
|-------|-------------|
| `creation_time` | Time when the association was created (Unix timestamp) |
| `mod_time` | Last modification time of the association (Unix timestamp) |
| `deleted` | Flag indicating if the association is deleted (0=active, 1=deleted) |
| `is_def` | Flag indicating if this is the default association |
| `id_assoc` | Unique association ID |
| `user` | Username in the association |
| `acct` | Account name in the association |
| `partition` | Partition name in the association |
| `parent_acct` | Parent account name |
| `lft` | Left-side value in nested set model |
| `rgt` | Right-side value in nested set model |
| `shares` | Fair-share allocation units |
| `max_jobs` | Maximum number of jobs allowed |
| `max_submit_jobs` | Maximum number of jobs that can be submitted |
| `max_tres_pj` | Maximum trackable resources per job |
| `max_tres_pn` | Maximum trackable resources per node |
| `max_tres_mins_pj` | Maximum trackable resource minutes per job |
| `max_tres_run_mins` | Maximum trackable resource runtime minutes |
| `max_wall_pj` | Maximum wall time per job |
| `grp_jobs` | Group limit on number of jobs |
| `grp_submit_jobs` | Group limit on number of submitted jobs |
| `grp_tres` | Group limit on trackable resources |
| `grp_tres_mins` | Group limit on trackable resource minutes |
| `grp_tres_run_mins` | Group limit on running trackable resource minutes |
| `grp_wall` | Group limit on wall time |
| `def_qos_id` | Default Quality of Service ID |
| `qos` | List of Quality of Service IDs allowed |
| `delta_qos` | Changes in QoS permissions |

#### `tacc_assoc_usage_day_table.csv` Field Descriptions

| Field | Description |
|-------|-------------|
| `creation_time` | Time when the record was created (Unix timestamp) |
| `mod_time` | Last modification time of the record (Unix timestamp) |
| `deleted` | Flag indicating if the record is deleted (0=active, 1=deleted) |
| `id` | Record ID |
| `id_tres` | Trackable resource ID |
| `time_start` | Start time of the accounting period (Unix timestamp) |
| `alloc_secs` | Total number of CPU-seconds allocated to this association |

---