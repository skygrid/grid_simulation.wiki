# platform
|File|Description|
|-----|----------|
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