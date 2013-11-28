`总结 非原创`
####原理
    该算法是直接插入排序的优化。先确定要插入的位置然后移位。

####算法实现

    public class BinaryInsertSort {
    
        public static void main(String[] args) {
    		int[] data = {8,3,5,7,1,4,10,9,6,2};
    		print(data);
    		binaryInsertSort(data);
    	}
    
    	private static void binaryInsertSort(int[] data) {
    		int temp,low,mid,high;
    		for(int i=1;i<data.length; i++){
    			temp = data[i];
    			low = 0;
    			high = i-1;
    			while(low<=high){
    				mid = (low+high)/2;
    				//此处为核心： 确定最终的位置
    				if(temp<data[mid]){
    					high = mid-1;
    				}else{
    					low = mid+1;
    				}
    			}
    			//数组移位
    			for(int j=i; j>=low+1; j--){
    				data[j] = data[j-1];
    			}
    			data[low]=temp;
    			print(data);
    		}
    	}
    
    	private static void print(int[] data) {
    		for(int i : data){
    			System.out.print(i+" ");
    		}
    		System.out.println();
    	}
    
    }
