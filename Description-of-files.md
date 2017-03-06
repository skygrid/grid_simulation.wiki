# platform
|File|Description|
|-----|----------|
|_`deployment.xml`_|Defines hosts simgrid processes live on|
|_`lhcb_capacities.csv`_|Contains tiers (cores, name, storages) information |
|_`platform.py`_|Generates a _`platform.xml`_ file|
|_`platform.xml`_|Contains grid topology: hosts(cores, storages), links, routes|
|_`Content/Tier1/*`_|File catalogues of all Tier1s and Tier0 storages|
|_`Content/Tier2/*`_|File catalogues of all Tier2s storages|
|_`Failures/Failure/*`_| Schedules of links break downs|

# InputData
|File|Description|
|-----|----------|
|_`little_jobs.yml`_|Jobs in `YAML` format. They will be enqueued in simulation|
|_`little_data.yml`_|Contains all datasets on all storages|
|_`SEs/*`_|Similar to _`Content/*`_|

# results
|File|Description|
|-----|----------|
|_`.`_|Contains jupyter notebooks with results and presentation|

# src
|File|SimGrid Processes|Functions|Description| 
|----|------------|----------|-------|
|_data_replicator.cpp_| `uploader`, `data_replicator`|
|_evil.cpp_|`evil`, `repair`| `plusOneCorruptedCore`, `minusOneCorruptedCore`|
|_executor.cpp_|`executor`,  `copy_tape_disk_process`, `download_read_file_process`,  `download_or_read_file`, `task_executor`,  |`get_input_file_path`,`my_on_exit`,`copy_from_tape_to_disk`,`plusOneActiveCore`, `minusOneActiveCore`
|_file_management.cpp_|`initialize_file_labels`,   `delete_unpopular_file`|`create_file_label`,`file_usage_counter`|
|_global_variables.cpp_|
|_job_requester.cpp_|`job_requester`|
|_killer.cpp_|`killer`|`die_or_not`|
|_main.cpp_|`main`|
|_matcher.cpp_||`matcher`, `-_calibration`, `-_DAM`, `-_tier2`, `create_current_queue`, `check_files_availability`|
|_my_structures.h_|header|
|_myfunc_list.h_|header|
|_parse_job_bkk.cpp_||`namespace YAML`, `parse_input_data`, `parse_jobs`, `find_first_date`, `charToEnum`, `input`|
|_rescheduling.cpp_||`rescheduling`, `rescheduling`|
|_scheduler.cpp_|`scheduler`||
|_tier1.cpp_|`tier1`, `executorLauncher`||
|_trace.cpp_|`tracer`|`declare_trace_variables`, `set_0_all_routes`|
|_tracer_host.cpp_||`addActiveCoreT`, `subActiveCoreT`, `addCorruptedCoreT`, `subCorruptedCoreT`|
|_tracer_link.cpp_||`tracer_traffic`|
|_tracer_storage.cpp_|`tracer_storage`| `cumulative_input_per_site`, `cumulative_output_per_site`, `dataset_number_change`, `addDatasetAmountT`, `minusDatasetAmountT`, `dataset_number`|
|_writeToFile.cpp_||`writeToFile`, `clearFile`, `writeAnomaly`|

# simgridoutput
|File|Description|
|----|------------|
|_`.`_|_`trace.csv`_, _`out.txt`_ files|