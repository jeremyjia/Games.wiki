package com;

public class Solution {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		// K颜色排序问题
		int k = 5;// 4
		int colurs[] = { 3, 1, 0, 3, 2, 4, 0, 1, 3, 0, 4, 1, 4, 2, 3, 2 };
		// int colurs[] = { 3, 1, 0, 3, 2, 0, 2, 1 };
		sortColors(colurs, k);
		for (int c : colurs) {
			System.out.println(c);
		}

	}

	static void sortColors(int a[], int k) {
		int index = 0;
		int left = 0;
		int right = a.length - 1;
		int min = 0;
		int max = k - 1;
		while (min < max) {
			while (index <= right) {
				if (a[index] == max) {
					swap(a, index, right);
					right--;
				} else if (a[index] == min) {
					swap(a, index, left);
					index++;
					left++;
				} else {
					index++;
				}
			}
			index = left;
			min = min + 1;
			max = max - 1;
		}

	}

	private static void swap(int[] a, int l, int r) {
		int temp = a[l];
		a[l] = a[r];
		a[r] = temp;

	}
}
