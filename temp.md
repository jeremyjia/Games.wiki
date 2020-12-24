#include "test.h"
#include "stdio.h"
#include "stdlib.h"

void bupSort(int a[], int n){

    for (size_t i = 0; i < n; i++)
     {
         for (size_t j = n-1; j>i; j--)
         {
             if (a[j-1]>a[j])
             {
                int temp = a[j];
                a[j] = a[j-1];
                a[j-1] = temp;
             }           
         }
         
     }
}
void quickSort(int a[], int s, int e)
{
    if(s>e) return;
    int piv = a[s];
    int i = s;
    int j = e;

    while (i<j)
    {
      while (i<j && a[j]>=piv)
      {
          --j;
      }
      a[i] = a[j];
      while (i<j && a[i]<=piv)
      {
          ++i;
      }
      a[j] = a[i];
    }
    a[i] = piv;
    quickSort(a, s, i-1);
    quickSort(a, i+1, e);
}

//求二叉数的最大宽度 -- 某一层最多的节点数
typedef struct TreeNode{
    int n;
    struct TreeNode *left, *right;
}TreeNode,*BiTree;

#define MAX_SIZE 100
int getMaxWidth(BiTree root)
{
    if (root == NULL) return 0;
    
    TreeNode* myQueue[MAX_SIZE];
    TreeNode* pCurrent = NULL;
    int front = 1;
    int rear = 1;
    int last = 1; //指向下一层的最右元素
    int nMaxWidth=0, nCount=0;
    myQueue[rear] = root;
    
    while (front <= last)
    {
        pCurrent = myQueue[front++];
        nCount++; //同层元素计数器
        if (pCurrent->left)
        {
            myQueue[++rear]= pCurrent->left;
        }
        if (pCurrent->right)
        {
            myQueue[++rear]= pCurrent->right;
        }
        if (front > last)
        {
            last = rear;
            if (nCount>nMaxWidth)
            {
                nMaxWidth = nCount;
            }
            nCount = 0;
        }              
    }

     return nMaxWidth;
}



#include "stdio.h"
#include "string.h"
#include "stdlib.h"
#include "test.h"

typedef struct Node{
    char *word;
    int n;
    struct Node *left, *right;
}Node,*BiTree;

void delSpelChar(char* str, char del)
{
    char *p1=str;
    char *p2=str;
    while (*p2 !='\0')
    {
        if (*p2 != del)
        {
            *p1 = *p2;  //将不删除的东西保留下来
            p1++;
        }   
        p2++;
    }
    *p1 = '\0';  //p1 is slow than p2;

}
void reverseString(char *str)
{
    char *pEnd = str;
    while(*pEnd){
       pEnd++;
    }
    pEnd--;
    char *pStart = str;
    
    while(pStart<pEnd)
    {
       char t= *pEnd;
       *pEnd = *pStart;
       *pStart = t;

       pStart++;
       pEnd--;
    }
}

int matchString(char *s, int n, char *p, int m)
{
    for (size_t i = 0; i <=n-m; i++)
    {
        int j = 0;
        while (j<m && s[i+j]==p[j])
        {
            j++;
        }
        if (j>=m)
        {
            return i;
        }             
    }
    return -1;
}

void insertSort(int a[], int n)
{
    for (int i = 1; i < n; i++)
    {
        int temp = a[i];
        int j = i-1;
        while (j>=0 && a[j]>temp)
        {
            a[j] = a[j-1];
            j--;
        }
        a[j+1] = temp;
    }    

}
void findCommon(int A[], int nA, int B[], int nB){
      insertSort(A, nA);
      insertSort(B, nB);

      int i=0;int j = 0;
      while (i<nA && j<nB)
      {
          if (A[i] == B[j])
          {
              printf("find a common %d\n",A[i]);
              i++;
              j++;
          }else if (A[i]<B[j])
          {
              i++;
          }else{
              j++;
          }       
      }
}

int main ()
{
    printf("This is jeremy!\n");
    int a[] = {1,3,2,5,4};
    int n = sizeof(a)/sizeof(a[0]);
     //bSort(a, n);
    //quickSort(a, 0, n-1);
    for (size_t i = 0; i < n; i++)
    {
        printf("%d\n", a[i]);
    }
    //String match
    char s[] = "abcdefghijk";
    char ps[] = "hij";
    int ns = strlen(s);
    int np= strlen(ps);
    int index = matchString(s,ns, ps, np );
    if (index>0){
        printf("Find the index of %d\n", index);
    }
    else{
        printf("Can't not find the string!\n");
    }

    //Reverse word by ' ' 
    char str[] = "how are you today";
    printf("%s\n", str);
    reverseString(str);
    char *p = str;
    char *begin = str;
    while(*p){
        if(*p == ' '){
            *p = '\0';
            reverseString(begin);
            *p = ' '; 
            p++;
            begin = p;
        }else{
            p++;
        }
    }
    reverseString(begin);
    printf("%s\n", str);

    //malloc 
    Node* head = (Node*)malloc(sizeof(Node));
    head->n = 1;
    free(head);

    //find common element between two arrays.
    int A[] = {5,4,4,3,3,2,1};
    int B[] = {3,4};
    int nA = sizeof(A)/sizeof(A[0]);
    int nB = sizeof(B)/sizeof(B[0]);
    findCommon(A, nA, B, nB);

    //
    char test[] = "abaaacdaefg";
    delSpelChar(test, 'a');
    printf("%s\n",test);
    //
    char ch, *word, buffer[100];
    FILE *fin;
    BiTree root=NULL;
    int i =0, tag;
    fin = fopen("input.txt","r");
    if(!fin){
       printf("Open file error!");
    }


    return 0;
}
