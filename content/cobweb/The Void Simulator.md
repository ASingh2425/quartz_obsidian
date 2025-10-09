public class VoidSimulator {

    static class Entity {
        String name;
        Entity(String n) { name = n; }
        void exist() { /* existence confirmed but pointless */ }
    }

    public static void main(String[] args) {
        Entity e = new Entity("Nothingness");
        for (int i = 0; i < 10; i++) {
            e.exist(); // does nothing repeatedly
        }
        // silence
    }
}
