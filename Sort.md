# 排序
## 冒泡排序
- 稳定排序
- 时间复杂度O（n^2）

```java
public static void main(String[] args) {
        int[] arr = new int[] {3,2,1,5,7,6};

        for (int i=0; i<arr.length-1; i++) {  // 排序趟数
            for (int j=0; j<arr.length-i-1; j++) {  // 两两进行比较，最值冒泡
                if (arr[j] < arr[j+1]) {
                    int temp = arr[j];
                    arr[j] = arr[j+1];
                    arr[j+1] = temp;
                }
            }
        }
        
        System.out.println(Arrays.toString(arr));
    }
```

## 快速排序
- **不稳定排序**，是冒泡排序的优化版本
- 平均时间复杂度O（n*logn）
- 最坏时间复杂度O（n^2）

```java
public static void main(String[] args) {
        int[] arr = new int[] {1,3,2,4,7,6,5};

        quickSort(arr, 0, arr.length-1);

        System.out.println(Arrays.toString(arr));
    }

    /**
     * 快速排序：获取中轴下标，再将数组一份为二进行迭代排序，来实现快速排序
     * @param arr
     * @param low
     * @param high
     */
    private static void quickSort(int[] arr, int low, int high) {
        if (low >= high) return;
    
        int mid = getMidIndex(arr, low, high);
        quickSort(arr, low, mid-1);
        quickSort(arr, mid+1, high);
    }   

    /**
     * 获取中轴在数组中的下标
     * @param arr
     * @param low
     * @param high
     * @return 
     */
    private static int getMidIndex(int[] arr, int low, int high) {
        int mid = arr[low];

        while (low < high) {
            while (low < high && arr[high] >= mid) --high;
            arr[low] = arr[high];

            while (low < high && arr[low] <= mid) ++low;
            arr[high] = arr[low];

            System.out.println(Arrays.toString(arr));
        }
        arr[low] = mid; // 中轴值重新记录

        return low;
    }
```

## 归并排序
- 选择排序中的高级排序方法，属于**稳定排序**
- 平均和最坏时间复杂度都是O（n*logn）

```java
public static void main(String[] args) {
        int[] arr = new int[] {1,3,2,4,7,6,5};

        mergeSort(arr, 0, arr.length-1);

        System.out.println(Arrays.toString(arr));
    }

    /**
     * 归并排序：将数组拆分成多个片段序列，然后两两合并
     * @param arr
     * @param low
     * @param high
     */
    private static void mergeSort(int[] arr, int low, int high) {
        if (low >= high) return;

        // 拆分数组
        int mid = (low + high) / 2;
        mergeSort(arr, low, mid);
        mergeSort(arr, mid+1, high);

        merge(arr, low, mid, high); // 合并所有序列
    }

    /**
     * 合并拆散的数组序列
     * @param arr
     * @param low
     * @param mid
     * @param high
     */
    private static void merge(int[] arr, int low, int mid, int high) {
        int[] tmp = new int[arr.length]; // 用做临时存储

        int i=low, j=mid+1, k=0;  
        while (i <= mid && j <= high) {
            if (arr[i] <= arr[j]) {
                tmp[k++] = arr[i++];
            }else {
                tmp[k++] = arr[j++];
            }
        }

        while (i <= mid) {
            tmp[k++] = arr[i++];
        }

        while (j <= high) {
            tmp[k++] = arr[j++];
        }

        for (int t=0; t<k; t++) {  // 将临时数组中排好序的值重新写入原数组
            arr[low+t] = tmp[t];
        }
    }
```