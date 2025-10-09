#include <iostream>
#include <vector>
#include <algorithm>

class Process {
public:
    void think() const {
        for (int i = 0; i < 100; ++i) {
            // Thought appears and disappears
            volatile int thought = i * i - i * i;
        }
    }
};

int main() {
    std::vector<Process> thoughts(10);
    for (auto &t : thoughts) {
        t.think();
    }
    // Silent contemplation
    return 0;
}
