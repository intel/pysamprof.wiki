### Environment variable(s):
* Product reads `PYSAMPROF_LOGGING`  
    * If it is set to “-“ it logs to stderr, otherwise it opens `$PYSAMPROF_LOGGING` for appending and logs there

### User-callable functions:  
#### C functions:
* `PyMODINIT_FUNC initpysamprof()`
    * Called automatically by `import pysamprof` statement in Python
    * If the caller is not the first process in profiling session this function retrieves collection parameters from server (result directory, sampling period, signal number)
    * If this process is not first in profiling session this function also starts sampling if the whole session is not paused
* `operation_result_t pysamprof_stop_collection(int has_gil, collection_state_t next_state)`
    * `has_gil` is interpreted as bool
    * Stops collection. If `next_state` is `cs_stopped` then all processes are unregistered from the server (collection finishes), if it is `cs_paused` then collection is only paused.
    * `has_gil` needs to be set to non-zero if caller owns Python GIL (needs for proper stopping and joining symbol gather thread)
* `operation_result_t pysamprof_enable_collection(collection_state_t state, const char* path, int period_msec, int signo, int64_t forked_parent_pid)`
    * Restrictions: `period_msec` must be positive, `signo` must be 0 on Windows and from 1 to `SIGRTMAX` on Linux, `forked_parent_pid` must be 0 on Windows and non-negative on Linux
    * The function enables collection; it plans to place trace files to path directory (created if missing) with `period_msec` period (using `signo` signal on Linux). Only registers caller if state is `cs_paused`, otherwise (if state is `cs_started`) also starts the collection.
    * Use `forked_parent_pid` to pass pid of parent forked process (i.e. the result of `fork()` call), used to duplicate symbols of parent process
* `long long pysamprof_api_request_server_pid(long long target_pid)`
    * tries to get server pid associated with `target_pid` process if server process exists
    * On error returns API_* error codes (defined in **_pysamprof.h**)
* `int pysamprof_api_start_collection(long long target_pid, const char* result_path, int sampling_period_msec, int signo)`
    * Sends ‘start collection message’ to server process with `target_pid`, other parameters have same meaning as in `pysamprof_enable_collection`
    * On error returns API_* error codes (defined in **_pysamprof.h**)
* `int pysamprof_api_pause_collection(long long target_pid)`
    * Sends ‘pause collection’ command to server process with `target_pid`; upon receiving the command server sends same ‘pause’ command to all processes in the session which pauses sampling in all the registered processes 
    * On error returns API_* error codes (defined in **_pysamprof.h**)
* `int pysamprof_api_resume_collection(long long target_pid)`
    * Sends ‘resume collection’   command to server process with `target_pid`, this resumes sampling of all registered processes in current profiling session
    * On error returns API_* error codes (defined in **_pysamprof.h**)
* `int pysamprof_api_stop_collection(long long target_pid)`
    * Sends ‘stop collection’ command to server process with `target_pid`, this stops sampling for all registered processes
    * On error returns API_* error codes (defined in **_pysamprof.h**)
#### Python functions:
* `pysamprof.start(path, rate_msec, signo)`
    * It is effectively a wrapper around `pysamprof_enable_collection(cs_running, path, rate_msec, signo, 0)`
* `pysamprof.pause_current()` – no arguments
    * Pauses sampling of current process
    * It is an error to pause a non-running collection
* `pysamprof.resume_current()` – no arguments
    * Resumes sampling of current process
    * It is an error to resume a non-paused collection
* `pysamprof.request_server_pid(target_pid)`
    * Effectively a wrapper around `pysamprof_api_request_server_pid(target_pid)`
