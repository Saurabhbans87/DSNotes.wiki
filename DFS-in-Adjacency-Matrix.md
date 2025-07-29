```java
import java.util.*;

public class MatrixGraphDFS {

    private int[][] matrix;
    private int numVertices;

    public MatrixGraphDFS(int vertices) {
        this.numVertices = vertices;
        this.matrix = new int[vertices][vertices]; // All initialized to 0
    }

    // Add an undirected edge between u and v
    public void addEdge(int u, int v) {
        matrix[u][v] = 1;
        matrix[v][u] = 1;
    }

    // Print the matrix (optional)
    public void printMatrix() {
        System.out.println("Adjacency Matrix:");
        for (int i = 0; i < numVertices; i++) {
            for (int j = 0; j < numVertices; j++) {
                System.out.print(matrix[i][j] + " ");
            }
            System.out.println();
        }
    }

    // ✅ DFS Traversal (Recursive)
    public void dfs(int start) {
        boolean[] visited = new boolean[numVertices];
        System.out.println("DFS (Recursive, Matrix) starting from node " + start + ":");
        dfsHelper(start, visited);
        System.out.println();
    }

    private void dfsHelper(int node, boolean[] visited) {
        visited[node] = true;
        System.out.print(node + " ");

        for (int neighbor = 0; neighbor < numVertices; neighbor++) {
            if (matrix[node][neighbor] == 1 && !visited[neighbor]) {
                dfsHelper(neighbor, visited);
            }
        }
    }

    // 🚀 Test it all
    public static void main(String[] args) {
        MatrixGraphDFS graph = new MatrixGraphDFS(4);

        // Create a sample graph
        // 0 -- 1
        // |    |
        // 2 -- 3
        graph.addEdge(0, 1);
        graph.addEdge(0, 2);
        graph.addEdge(1, 3);
        graph.addEdge(2, 3);

        graph.printMatrix();      // Optional
        graph.dfs(0);             // DFS from node 0
    }
}
```