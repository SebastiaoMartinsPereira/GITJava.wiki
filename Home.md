Welcome to the GITJava wiki!

import java.util.Random;


public class Exercicios {

	
	public static int[] preencherArray(int[] array)
	{
	     Random ram = new Random();
	     
	     
	     for(int i = 0 ; i<=array.length-1;i++){
	    	 
	    	 array[i]=ram.nextInt(500);
	     }
	     
	     return array;
	}
	
	public static double calcMediaValores(int[] array){
		
		double sum =0;
		
		for (int i : array) {
			
			sum+= i;
		}
		
		return sum / array.length;
	}
	
	public static int qtdMaiorMedia(int[] array, double media){
		
		int count = 0;
		for (int i : array) {
			
			if(i>media){
				count++;
			}
		}
		
		return count;
	}
	
	public static void exibeValoresVetorArray(int[] array){
			
		for(int i = 0 ;i<= array.length-1;i++){
			
			if(i%10==0){
				System.out.println("");
			}
				System.out.print(String.format("--%3d  ", array[i]));		
		}	
		
		System.out.println(" \n\n");
	}
}