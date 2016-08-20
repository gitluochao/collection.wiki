# ArrayList
    private static final long serialVersionUID = 8683452581122892189L;

    /**
     * Default initial capacity. 默认大小为10
     */
    private static final int DEFAULT_CAPACITY = 10;

    /**
     * Shared empty array instance used for empty instances.
     */
    private static final Object[] EMPTY_ELEMENTDATA = {};

    /**
     * The array buffer into which the elements of the ArrayList are stored.
     * The capacity of the ArrayList is the length of this array buffer. Any
     * empty ArrayList with elementData == EMPTY_ELEMENTDATA will be expanded to
     * DEFAULT_CAPACITY when the first element is added.
     */
    private transient Object[] elementData;

    /**
     * The size of the ArrayList (the number of elements it contains).
     *
     * @serial size维护List大小
     */
    private int size;

    public boolean add(E e) {
        //确定容量是否超过10 如果超过10 那么扩容
        ensureCapacityInternal(size + 1);  // Increments modCount!!
        elementData[size++] = e;
        return true;
    }

    private void ensureCapacityInternal(int minCapacity) {
        if (elementData == EMPTY_ELEMENTDATA) {
            minCapacity = Math.max(DEFAULT_CAPACITY, minCapacity);
        }
        //扩容 minCapacity 这次需要的容量
        ensureExplicitCapacity(minCapacity);
    }
    
    private void ensureExplicitCapacity(int minCapacity) {
        //扩容次数
        modCount++;

        // overflow-conscious code
        if (minCapacity - elementData.length > 0)
            //容量比较小，进行扩容
            grow(minCapacity);
    }
    private void grow(int minCapacity) {
        // overflow-conscious code 获取
        int oldCapacity = elementData.length;
        //在原来的容量的基础每次增加一半
        int newCapacity = oldCapacity + (oldCapacity >> 1);
        if (newCapacity - minCapacity < 0)
            newCapacity = minCapacity;
        //当达到最大空间时候，开始大步扩容
        if (newCapacity - MAX_ARRAY_SIZE > 0)
             //数组的最大空间2的31次方
            newCapacity = hugeCapacity(minCapacity);
        // minCapacity is usually close to size, so this is a win:
        //老数组 原始 copy到新数组 
        elementData = Arrays.copyOf(elementData, newCapacity);
    }
      /*
     * Private remove method that skips bounds checking and does not
     * return the value removed.
     */
    private void fastRemove(int index) {
        modCount++;
        int numMoved = size - index - 1;
         //删除一个元素，后面的元素向前移动
        if (numMoved > 0)
            System.arraycopy(elementData, index+1, elementData, index,
                             numMoved);
        elementData[--size] = null; // clear to let GC do its work
    }
