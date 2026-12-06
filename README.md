# Unit-8-BFS-Graphs
"""
===========================================================
UNIT 8 DISCUSSION: BREADTH-FIRST SEARCH (BFS)
===========================================================

STUDENT INSTRUCTIONS:

This assignment is designed to help you understand how graphs
are traversed using Breadth-First Search (BFS) and how this
applies to real-world systems (e.g., networks, routes,
social connections).

===========================================================
"""

from collections import deque


def bfs(graph, start):
    """
    TODO (Student):
    Implement Breadth-First Search (BFS).

    Requirements:
    - Use a queue to manage traversal order.
    - Track visited nodes to prevent revisiting nodes.
    - Visit nodes level by level.
    - Return the order in which nodes were visited.

    Add comments explaining:
    - Why a queue is used.
    - Why neighbors are added to the queue.
    - How BFS differs from depth-first traversal.
    """

    """
       Breadth-First Search (BFS)

       BFS uses a queue to visit nodes level by level.
       Unlike Depth-First Search (DFS), which explores
       one branch as deeply as possible before backtracking,
       BFS explores all neighboring nodes first.

       Returns:
           List containing the nodes in the order visited.
       """

    # Handle missing start node safely
    if start not in graph:
        return []

    visited = set()
    traversal_order = []

    # Queue is used because it follows FIFO
    # (First In, First Out) order.
    queue = deque([start])

    visited.add(start)

    while queue:
        current = queue.popleft()
        traversal_order.append(current)

        # Add all unvisited neighbors to the queue
        # so they can be visited on the next level.
        for neighbor in graph[current]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return traversal_order


def main():
    print("=== UNIT 8: BREADTH-FIRST SEARCH ===")

    # ===============================
    # TODO (Student): CREATE A GRAPH
    # ===============================
    #
    # Requirements:
    # 1. Create a graph using an adjacency list.
    # 2. Include at least 6 nodes.
    # 3. Include multiple connections between nodes.
    # 4. Clearly display the graph structure.
    # 5. Use comments to explain what the nodes and edges represent.

    #
    # This graph represents a simple computer network.
    #
    # Nodes:
    # A = Main Server
    # B = Router 1
    # C = Router 2
    # D = Workstation 1
    # E = Workstation 2
    # F = Printer
    #
    # Edges represent network connections.
    #

    graph = {
        "A": ["B", "C"],
        "B": ["A", "D", "E"],
        "C": ["A", "F"],
        "D": ["B"],
        "E": ["B", "F"],
        "F": ["C", "E"]
    }

    print("\n=== GRAPH STRUCTURE ===")
    for node, connections in graph.items():
        print(f"{node} -> {connections}")

    # ===============================
    # TODO (Student): BFS TRAVERSAL
    # ===============================
    #
    # Requirements:
    # 1. Select a starting node.
    # 2. Perform BFS traversal.
    # 3. Display the traversal order.
    # 4. Use comments to explain how BFS visits nodes level by level.
    # 5. Add at least one additional node or edge
    #    and demonstrate the updated traversal.

        #
        # Starting at node A:
        # Level 0: A
        # Level 1: B, C
        # Level 2: D, E, F
        #
        # BFS visits all nodes at one level before moving
        # to the next level.
        #

        print("\n=== BFS TRAVERSAL ===")

        start_node = "A"
        result = bfs(graph, start_node)

        print(f"Starting Node: {start_node}")
        print("Traversal Order:", result)

        # Add a node and edge
        graph["G"] = ["E"]
        graph["E"].append("G")

        print("\nUpdated Graph (Added Node G connected to E)")
        for current_node, connected_nodes in graph.items():
            print(f"{current_node} -> {connected_nodes}")

        updated_result = bfs(graph, start_node)

        print("\nUpdated BFS Traversal:")
        print(updated_result)

    # ===============================
    # TODO (Student): EDGE CASES
    # ===============================
    #
    # Demonstrate at least two edge cases.
    #
    # Example ideas:
    # - Start from a different node
    # - Use a disconnected graph
    # - Handle a missing start node safely
    # - Graph containing only one node
    # - Empty graph
    #
    # Explain what happens in each case.

    print("\n=== EDGE CASE TESTS ===")
    # Edge Case 1: Different Starting Node
    print("\nEdge Case 1: Start BFS from node C")
    print("Traversal:", bfs(graph, "C"))
    print("Explanation: BFS begins at C and explores its neighbors first.")

    # Edge Case 2: Missing Start Node
    print("\nEdge Case 2: Missing Start Node")
    print("Traversal:", bfs(graph, "Z"))
    print("Explanation: Node Z does not exist, so an empty list is returned.")

    # Edge Case 3: Single Node Graph
    single_graph = {
        "X": []
    }

    print("\nEdge Case 3: Single Node Graph")
    print("Traversal:", bfs(single_graph, "X"))
    print("Explanation: Only one node exists, so it is visited once.")

    # Edge Case 4: Empty Graph
    empty_graph = {}

    print("\nEdge Case 4: Empty Graph")
    print("Traversal:", bfs(empty_graph, "A"))
    print("Explanation: No nodes exist, so the traversal is empty.")


if __name__ == "__main__":
    main()
