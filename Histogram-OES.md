```cpp
#include <fstream>
#include <vector>
#include <string>

void dumpIntArrayToCSV(const std::vector<int>& data, const std::string& filename) {
    std::ofstream file(filename);
    if (!file.is_open()) {
        fprintf(stderr, "Failed to open file: %s\n", filename.c_str());
        return;
    }

    for (size_t i = 0; i < data.size(); ++i) {
        file << data[i];
        if (i != data.size() - 1)
            file << ",";
    }
    file << "\n";
    file.close();
}
```