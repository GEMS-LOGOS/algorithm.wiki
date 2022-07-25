## 21.1 도입

* 선형으로 표현하기 어려운 형태의 자료 중 흔한 것으로 계층 구조가 있음
* 자료 간의 상하위 관계나 포함 관계가 존재하느 ㄴ경우 계층 구조가 생김
* 계층적 구조를 갖는 자료들을 표현하기 위한 자료 구조가 바로 트리
* 노드가 가지를 쳐서 뻗어가는 모양이 나무와 비슷해서 트리라는 이름이 붙었다고 함
* 초기에는 현실세계의 개념을 추상화 한 개념으로 사용되었지만, 탐색형 자료 구조로도 유용하게 쓰임

## 21.15 기초 정의와 용어

* 트리는 하나의 루트 노드를 갖는다.
* 루트 노드는 0개 이상의 자식 노드를 갖고 있다.
* 그 자식 노드 또한 0개 이상의 자식 노드를 갖고 있고, 이는 반복적으로 정의됨
* 노드(node)들과 노드들을 연결하는 간선(edge)들로 구성되어 있음
* 트리에는 사이클(cycle)이 존재할 수 없음
* 노드들은 특정 순서로 나열될 수도 있고 그럴 수 없을 수도..
* 각 노드는 부모 노드로의 연결이 있을 수도 있고 없을 수도..
* 각 노드는 어떤 자료형으로도 표현 가능
* 루트에서 어떤 노드에 도달하기 위해 거쳐야 하는 간선의 수를 `depth` 라고 부름
* 트리에서 가장 깊숙히 있느 ㄴ노드의 깊이를 트리의 높이 `height` 라고 부름
* 트리는 `재귀적 성질` 을 가지고 있음, 하위 트리가 `서브 트리` 취급을 받을 수 있기 때문
* 그래프의 한 종류이다. ‘최소 연결 트리’ 라고도 불린다.
* 트리는 계층 모델 이다.
* 트리는 DAG(Directed Acyclic Graphs, 방향성이 있는 비순환 그래프)의 한 종류이다.
* loop나 circuit이 없다. 당연히 self-loop도 없다.
* 노드가 N개인 트리는 항상 N-1개의 간선(edge)을 가진다.
* 즉, 간선은 항상 (정점의 개수 - 1) 만큼을 가진다.
* 루트에서 어떤 노드로 가는 경로는 유일하다.
* 임의의 두 노드 간의 경로도 유일하다. 즉, 두 개의 정점 사이에 반드시 1개의 경로만을 가진다.
* 한 개의 루트 노드만이 존재하며 모든 자식 노드는 한 개의 부모 노드만을 가진다.
* 부모-자식 관계이므로 흐름은 top-bottom 아니면 bottom-top으로 이루어진다.
* 순회는 Pre-order, In-order 아니면 Post-order로 이루어진다. 이 3가지 모두 DFS/BFS 안에 있다.
* 트리는 이진 트리, 이진 탐색 트리, 균형 트리(AVL 트리, red-black 트리), 이진 힙(최대힙, 최소힙) 등이 있다.

## 21.2 트리의 순회

* IN ORDER
```c
void inOrderTraversal(TreeNode node) {
  if(node != null) {
   inOrderTraversal(node.left);
   visit(node);
   inOrderTraversal(node.right);
  }
}
```

* PRE ORDER
```c
void preOrderTraversal(TreeNode node) {
  if(node != null) {
   visit(node);
   preOrderTraversal(node.left);
   preOrderTraversal(node.right);
  }
}
```

* POST ORDER
```c
void postOrderTraversal(TreeNode node) {
  if(node != null) {
   postOrderTraversal(node.left);
   postOrderTraversal(node.right);
   visit(node);
  }
}
```

* Full Binary Tree
* Complete Binary Tree
* Perfect Binary Tree