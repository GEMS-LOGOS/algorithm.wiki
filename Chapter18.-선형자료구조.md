## 18.1 도입

* 일렬로 늘어선 같은 종류의 자료 여러 개를 저장히기 위한 가장 기초적인 자료 구조는 배열
* 배열(리스트)이라는 `ADT` 타입의 구현체로 `ArrayList`, `LinkedList` 가 대표적


## 18.2 동적 배열

* 배열의 가장 큰 문제는 생성시에 사이즈를 고정해야 한다는 것
* 이 문제를 해결하기 위해 고안 된 것이 `Dynamic Array` 를 의미함

### 동적배열의 재할당 전략

* 고민해보자
```text
1. 만일 1부터 10000까지 배열에 담는다고 가정하고, 사이즈 증가율 숫자가 100부터, 100개씩이라면?
2. 동일하게 배열에 담는다고 가정하고, 사이즈 증가율(capacity) 가 1부터 2배씩이라면?
```

## 실제로 자바를 이용한 구현

```java
/**
 * Arraylist 구현 (단 제너릭스는 사용하지 않았음)
 */

public class ArrayList {
    private Object[] arr = null;
    private int capacity = 0;
    private int size = 0;

    /* 생성자 */
    ArrayList(){
        this.capacity = 1;
        arr = new Object[this.capacity];
        this.size = 0;
    }
    ArrayList(int capacity){
        this.capacity = capacity;
        this.arr = new Object[capacity];
        this.size = 0;
    }

    public void add(Object element){
        if(this.size == this.capacity)
            expandArray();
        
        arr[this.size++] = element;
    }

    public void add(int index, Object element){
        if(this.size == this.capacity)
            expandArray();
        
        for(int i = this.size; i >= index; i--)
            arr[i] = arr[i - 1];

        arr[index] = element;
        this.size++;
    }

    public void addFirst(Object element){
        add(0, element);
    }

    public Object get(int index){
        if(index >= this.size || index < 0) return null;

        return this.arr[index];
    }

    public Object remove(int index){
        if(index >= this.size || index < 0) return null;
        Object res = this.arr[index];

        for(int i = index; i < this.size - 1; i--)
            arr[i] = arr[i + 1];

        this.size--;

        return res;
    }

    public void reset(){
        this.arr = new Object[this.capacity];
    }

    public int size(){
        return this.size;
    }


    private void expandArray(){
        this.capacity *= 2;

        this.arr = copyArr(this.capacity);
    }

    private Object[] copyArr(int size){
        Object[] aTempArr = new Object[this.capacity];

        for(int i = 0; i < this.arr.length; i++){
            aTempArr[i] = this.arr[i];
        }
        return aTempArr;
    }
}
```

```java
/**
 * @author  Josh Bloch
 * @see     List
 * @see     ArrayList
 * @since 1.2
 * @param <E> the type of elements held in this collection
 */

public class LinkedList<E> { ... }
```

### Joshua Bloch..
<img width="597" alt="image" src="https://user-images.githubusercontent.com/58278026/175934194-60240735-244c-4f27-9fdb-15d2b6be70a8.png">

