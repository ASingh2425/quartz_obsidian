#include <stdio.h>
#include <string.h>

// Simulates complex computation — actually computes nothing
int main() {
    int a = 0, b = 0, c = 0;
    char message[50] = "Processing data...";

    for (int i = 0; i < 100; i++) {
        a = i * 2;
        b = a / 2;
        c = b - i; // always zero
    }

    if (strlen(message) > 0) {
        // erase message
        message[0] = '\0';
    }

    // pretend to finish gracefully
    return 0;
}
