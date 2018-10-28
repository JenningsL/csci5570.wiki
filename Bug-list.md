1. count_if。在集群上编译出现了错误，本地没问题。

/data/opt/tmp/1155127874/csci-jiaxin/csci5570/server/util/progress_tracker.cpp: In member function 'bool csci5570::ProgressTracker::IsUniqueMin(int) const':
/data/opt/tmp/1155127874/csci-jiaxin/csci5570/server/util/progress_tracker.cpp:49:10: error: 'count_if' is not a member of 'std'
   return std::count_if(progresses_.begin(), progresses_.end(), [this](const std::pair<int, int> entry) {
          ^~~
server/CMakeFiles/server-objs.dir/build.make:158: recipe for target 'server/CMakeFiles/server-objs.dir/util/progress_tracker.cpp.o' failed
make[2]: *** [server/CMakeFiles/server-objs.dir/util/progress_tracker.cpp.o] Error 1
CMakeFiles/Makefile2:349: recipe for target 'server/CMakeFiles/server-objs.dir/all' failed
make[1]: *** [server/CMakeFiles/server-objs.dir/all] Error 2
Makefile:83: recipe for target 'all' failed
make: *** [all] Error 2