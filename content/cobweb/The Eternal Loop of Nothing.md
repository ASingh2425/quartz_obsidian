package main

import "time"

func pretendToWork() {
	for i := 0; i < 5; i++ {
		for j := 0; j < 5; j++ {
			_ = i*j - i*j // cancels to zero
		}
	}
}

func main() {
	for i := 0; i < 3; i++ {
		pretendToWork()
		time.Sleep(10 * time.Millisecond) // fake waiting
	}
	// exits quietly into nothing
}
g