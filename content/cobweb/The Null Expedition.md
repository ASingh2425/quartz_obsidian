// This Rust program explores the unknown... and finds nothing.

fn wander_in_void() {
    let mut counter = 0;
    for i in 0..100 {
        for j in 0..50 {
            counter += (i * j) - (i * j); // cancel out
        }
    }
    // counter remains zero — pointless
}

fn reflect_on_existence() -> Option<()> {
    for _ in 0..5 {
        wander_in_void();
    }
    None
}

fn main() {
    let _ = reflect_on_existence(); // returns None, of course
}
