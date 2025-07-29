In Breadth-First Search, we explore nodes level-by-level starting from the source node.

✅ Core BFS Logic:
Use a Queue (FIFO) to keep track of the next nodes to visit

Use a visited array to avoid cycles or repeated visits

Enqueue the start node and explore all its neighbors, then their neighbors, etc.

```java
import java.util.*;

public class MatrixGraphBFS {

    private int[][] matrix;
    private int numVertices;

    public MatrixGraphBFS(int vertices) {
        this.numVertices = vertices;
        this.matrix = new int[vertices][vertices];
    }

    // Add an undirected edge between u and v
    public void addEdge(int u, int v) {
        matrix[u][v] = 1;
        matrix[v][u] = 1;
    }

    // Optional: print the adjacency matrix
    public void printMatrix() {
        System.out.println("Adjacency Matrix:");
        for (int i = 0; i < numVertices; i++) {
            for (int j = 0; j < numVertices; j++) {
                System.out.print(matrix[i][j] + " ");
            }
            System.out.println();
        }
    }

    // ✅ BFS Traversal (Iterative)
    public void bfs(int start) {
        boolean[] visited = new boolean[numVertices];
        Queue<Integer> queue = new LinkedList<>();

        System.out.println("BFS (Iterative, Matrix) starting from node " + start + ":");

        queue.add(start);
        visited[start] = true;

        while (!queue.isEmpty()) {
            int node = queue.poll();
            System.out.print(node + " ");

            for (int neighbor = 0; neighbor < numVertices; neighbor++) {
                if (matrix[node][neighbor] == 1 && !visited[neighbor]) {
                    queue.add(neighbor);
                    visited[neighbor] = true;
                }
            }
        }

        System.out.println();
    }

    // 🚀 Main method to test
    public static void main(String[] args) {
        MatrixGraphBFS graph = new MatrixGraphBFS(4);

        // Graph:
        // 0 -- 1
        // |    |
        // 2 -- 3
        graph.addEdge(0, 1);
        graph.addEdge(0, 2);
        graph.addEdge(1, 3);
        graph.addEdge(

```