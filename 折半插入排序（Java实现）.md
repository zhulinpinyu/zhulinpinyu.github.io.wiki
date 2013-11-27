
BinaryInsertSort

    public class BinaryInsertSort {
    
        public static void main(String[] args) {
    		int[] array = {16,3,1,6,9,4,2,7,5,8};
    		binaryInsertSort(array);
    		print(array);
    	}
    
    	private static void print(int[] array) {
    		for(int i: array){
    			System.out.print(i+" ");
    		}
    	}
    
    	private static void binaryInsertSort(int[] array) {
    		int low, mid, high;
    		for(int i=1; i<array.length; i++){
    			low = 0;
    			high = i-1;
    			int temp = array[i];
    			while(low<=high){
    				mid= (low + high)/2;
    				if(temp<array[mid]){
    					high = mid-1;
    				}else{
    					low = mid+1;
    				}
    			}
    			for(int j=i; j>=low+1; j--){
    				array[j] = array[j-1];
    			}
    			array[low] = temp;
    			print(array);
    			System.out.println();
    		}
    		
    	}
    }
