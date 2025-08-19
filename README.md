# Linked-List-Cycle-II-Detect-Cycle-Start-Node-
# Given the head of a linked list, return the node where the cycle begins. If there is no cycle, return null.
A cycle exists in a linked list if a node can be visited again by continuously following the next pointer.
Internally, pos is used to denote the index of the node that the tail connects to.
pos = -1 indicates no cycle.

# 🔹 Examples

Example 1
Input: head = [3,2,0,-4], pos = 1
Output: tail connects to node index 1

Example 2
Input: head = [1,2], pos = 0
Output: tail connects to node index 0

Example 3
Input: head = [1], pos = -1
Output: no cycle

# ⚡ Constraints

The number of nodes in the list is in the range [0, 10^4].

-10^5 <= Node.val <= 10^5

pos is -1 or a valid index in the linked list.

# 🚀 Approach

Use Floyd’s Tortoise and Hare Algorithm (two-pointer method).

First detect if a cycle exists.

If a cycle is detected, reset one pointer to head and move both one step at a time.

The node where they meet is the start of the cycle.
