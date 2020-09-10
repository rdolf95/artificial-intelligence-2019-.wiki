# # Artificial Intelligence 
## Programming Assignment1 :  DFS, BFS, DFID

### How to use
1. assignment1 디렉토리에 5개의 java 파일 Board.java, DFS.java, BFS.java, DFID.java, SearchTest.java 가 있다.
2. 컴파일을 위해 다음을 입력한다.

```
$ javac *.java -d .
```

3. 컴파일이 완료되면 5개의 class 는 assignment1 package 로 묶여있으므로 assignment1 디렉토리가 생긴다.
4. 프로그램의 main method 는 SearchTest class 에 있다. 실행을 위해 다음을 입력한다.

```
$ java assignment1.SearchTest [N] [출력파일 절대경로]
```

5. 실행 후 출력파일의 절대경로에 resultN.txt 가 생성되는것을 확인 할 수 있다.
6. 또한 assignment1 디렉토리에  runnable jar 파일을 생성해 놓았으니 jar 파일을 이용해 프로그램을 실행 할 수도 있다.

```
java -jar 2015004493.jar [N] [출력파일 절대경로]
```

프로그램 실행 예시 스크린샷

<img width="1264" alt="스크린샷 2019-09-17 오후 3 37 44" src="https://user-images.githubusercontent.com/52916418/92685553-e6aadc80-f372-11ea-8f4b-7a349437533f.png">
<img width="1262" alt="스크린샷 2019-09-17 오후 3 41 44" src="https://user-images.githubusercontent.com/52916418/92685564-ed395400-f372-11ea-9f61-096561baceb5.png">
<img width="1265" alt="스크린샷 2019-09-17 오후 3 42 35" src="https://user-images.githubusercontent.com/52916418/92685652-270a5a80-f373-11ea-9653-c71eb083e37f.png">


### Implementation
#### Board class
Queen 들의 각각 다른 배치를 갖는 체스판을 객체로 만들었다. (Board class)
* Board class 에는 각 row 마다 queen 의 column 위치를 나타내는 pieces 를 list 로 갖고 있다.

```
private ArrayList<Integer> pieces;
```

* Board 의 constructor 에서는 부모의 queen pieces list 를 인자로 받고, 다음 row 에 새로운 queen 을 추가한다.

```
public Board(int lines, ArrayList<Integer> pieces, int nPiece) {
		this.lines = lines;
		this.pieces = new ArrayList<Integer>();
		this.pieces.addAll(pieces);
		this.pieces.add(nPiece);
		this.piecesNum = this.pieces.size();
	}
```

* Goal test 는 Board 객체에서 한다. 체스 board 모든 row 에 queen 이 있어야 하고, 같은 column 과 대각선 방향으로 겹치는 queen 이 없어야 한다.

```
public boolean goal_Test() {
		if (piecesNum != lines) {	
			return false;
		}
		for(int i=0; i<lines; i++) {
			int current = pieces.get(i);
			for(int j=i+1; j<lines; j++) {
				int compared = pieces.get(j);
				if(current == compared 
					|| current + (i-j) == compared 
					|| current - (i-j) == compared) {
					return false;
				}
			}
		}
		return true;
	}
```


DFS, BFS, DFID 를 사용한 각각의 search 를 하기 위해 각각 class 를 만들었다.
#### BFS
* BFS class 에서는 fringe 로 FIFO queue 를 사용한다. java.util 의 queue interface 와 linked list class 를 사용하였다.

```
public BFS(int lines) {
	this.lines = lines;
	this.fringe = new LinkedList<Board>();
}
```

* BFS 에서 child 를 expand 를 할 때 현재 board 의 마지막 row 다음 row 에 queen 을 각 column 마다 추가하여 새 board 객체를 만든다.

```
public void expand(Board current) {
	if (current.getPiecesNum() >= lines) {
		return;
	}
	for(int i = 0; i < lines; i++) {
		fringe.offer(new Board(lines, current.getPieces(), i));
	}
	return;
}
```

* Search method 에서 n-queens 에 대한 답을 검색한다.  Fringe 에서 나온 node 의 goal test 와 expand 를 반복하여 fringe goal test 에서 정답이 나오거나 fringe 가 비어 있을 때 즉, 정답을 찾을 수 없을 때까지 반복한다.

```
public Board searh() {
		Board current = new Board(lines);
		expand(current);
		while(!fringe.isEmpty()) {
			current = fringe.poll();
			if(current.goal_Test()) {
				return current;	
			}
			expand(current);
		}
		return null;
	}	 
```

#### DFS
* DFS 에서는 BFS 와 달리 fringe 로 LIFO queue, 즉 stack 을 사용한다. java.util 의 stack class 를 사용하였다.

```
public DFS(int lines){
	this.lines = lines;
	this.fringe = new Stack<Board>();
}
```

* DFS에서도 BFS 와 비슷한 방법으로 expand 와 search 를 구현하였다.

```
public void expand(Board current) {
	if (current.getPiecesNum() >= lines) {
		return;		
	}	
	for(int i = 0; i < lines; i++) {
		fringe.push(new Board(lines, current.getPieces(), i));
	}
	return;
}
```

```
public Board searh() {
	Board current = new Board(lines);
	expand(current);
	while(!fringe.isEmpty()) {
		current = fringe.poll();
		if(current.goal_Test()) {
				return current;
		}
		expand(current);
	}
	return null;
}
```

#### DFID
* DFID 는 depth 의 한계가 있다는점을 제외하면 DFS 와 검색 방법이 동일하다. 비슷한점이 많으므로 DFS class 를 상속하였다.
* Expand 는 DFS 와 동일한 방법으로 하고, Search 할 때 점차 depth 의 한계를 늘리며 검색 할수 있도록 하였다.

```
for (int depth = 0; depth<lines; depth++) {
	current = new Board(lines);
	expand(current);
	while(!fringe.isEmpty()) {
		current = fringe.poll();
		if(current.goal_Test()) {
				return current;
		}
		expand(current);
	}
	return null;
}
```


#### Search Test
* Search test 에서는 DFS, BFS, DFID 를 test 할 수 있도록 search 를 진행하고, 실행 시간을 측정하였다.

```
stime = System.currentTimeMillis();
Board answer = dfs.searh();
etime = System.currentTimeMillis(); 

(...)

stime = System.currentTimeMillis();
Board answer = bfs.searh();
etime = System.currentTimeMillis(); 

(...)

stime = System.currentTimeMillis();
Board answer = dfid.searh();
etime = System.currentTimeMillis(); 
```


### 결과 분석

* N 이 1,4,5,6,7 일때는 정답을 잘 찾아냈다.

N = 1
<img width="767" alt="스크린샷 2019-09-17 오후 4 24 55" src="https://user-images.githubusercontent.com/52916418/92685752-58832600-f373-11ea-809e-f48e05b3541b.png">
   N = 4
<img width="767" alt="스크린샷 2019-09-17 오후 4 25 06" src="https://user-images.githubusercontent.com/52916418/92685760-5c16ad00-f373-11ea-8856-d141aca308c3.png">
N = 5
<img width="767" alt="스크린샷 2019-09-17 오후 4 25 13" src="https://user-images.githubusercontent.com/52916418/92685769-6042ca80-f373-11ea-96f8-ddbf8525c17b.png">
N = 6
<img width="767" alt="스크린샷 2019-09-17 오후 4 25 16" src="https://user-images.githubusercontent.com/52916418/92685782-65a01500-f373-11ea-9c62-5796855821b5.png">
N = 7
<img width="767" alt="스크린샷 2019-09-17 오후 4 25 19" src="https://user-images.githubusercontent.com/52916418/92686272-4c4b9880-f374-11ea-8dd1-22867c3e81aa.png">


* N 이 2, 3 일때는 정답을 찾을 수 없었다.

N = 2
<img width="767" alt="스크린샷 2019-09-17 오후 4 24 58" src="https://user-images.githubusercontent.com/52916418/92685834-79e41200-f373-11ea-859a-96bb7fdb6d93.png">
N = 3
<img width="767" alt="스크린샷 2019-09-17 오후 4 25 02" src="https://user-images.githubusercontent.com/52916418/92685843-7badd580-f373-11ea-8df6-2d993c5df410.png">

* N 이 8 이상 일때는 BFS 에서 expand 힐때 모든 node 를 expand 하다보니 메모리가 많이 소비되어  OutOfMemoryError 가 발생하였다.
<img width="1265" alt="스크린샷 2019-09-17 오후 4 28 27" src="https://user-images.githubusercontent.com/52916418/92685889-8e280f00-f373-11ea-8bff-cd08dd91d002.png">

<br><br><br><br>

* 결과를 전체적으로 보면, N이 작을때는 BFS, DFS, DFID 의 성능이 별 차이 없었지만, N 이 커질수록 DFS > DFID > BFS 순으로 성능이 좋은걸 볼 수 있었다.
	* 그 이유는 N queens 문제의 특성상 항상 가장 깊은 depth 에 있는 node 에서만 답을 구할 수 있기 때문에 중간에서 답이 나올 수록 유리한 DFID 와 BFS는 성능이 낮아질 수 밖에 없었다.
	* 또한, 모든 노드를 expand 해야하는 BFS는 8^8 개의 node 를 expand 하지 못하고 메모리가 부족하게 되는 것을 알 수 있었다.







