```cpp
#include <vector>
#include <string>
#include <dirent.h>
#include <cstring>
#include <sys/stat.h>

bool hasFontExtension(const char* name) {
    const char* exts[] = {".ttf", ".ttc", ".otf"};
    for (const char* ext : exts) {
        if (strstr(name, ext)) return true;
    }
    return false;
}

void findNotoSansFonts(std::vector<std::string>& fontPaths) {
    const char* fontDir = "/system/fonts";
    DIR* dir = opendir(fontDir);
    if (!dir) {
        perror("opendir failed");
        return;
    }

    struct dirent* entry;
    while ((entry = readdir(dir)) != nullptr) {
        const char* name = entry->d_name;

        // Kiểm tra nếu tên chứa "NotoSans" và có phần đuôi hợp lệ
        if (strstr(name, "NotoSans") && hasFontExtension(name)) {
            std::string fullPath = std::string(fontDir) + "/" + name;

            // Kiểm tra thật sự là file
            struct stat st{};
            if (stat(fullPath.c_str(), &st) == 0 && S_ISREG(st.st_mode)) {
                fontPaths.push_back(fullPath);
            }
        }
    }

    closedir(dir);
}
```