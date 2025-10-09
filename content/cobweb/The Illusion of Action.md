// This program simulates activity while doing nothing at all.

class Worker {
  constructor(task) {
    this.task = task;
  }
  perform() {
    for (let i = 0; i < 1000; i++) {
      Math.sqrt(i * i - i * i); // cancels itself out
    }
  }
}

function main() {
  const w = new Worker("Simulated Operation");
  w.perform();
  // no output, no effect, no purpose
}

main();
