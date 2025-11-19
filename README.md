#include <iostream>
#include <stdlib.h>
using namespace std;

#define MaxSize 100
typedef int ElemType;   //定义列表中元素的类型 —— 便于修改


//定义指针结构体
typedef struct 
{
    ElemType data[MaxSize];
    int length;
}SeqList;


//初始化列表函数
void initList(SeqList *L)
{
    L->length = 0;
}


//在尾部添加元素
int appendElem(SeqList *L, ElemType e)
{
    if(L->length >= MaxSize)
    {
        printf("顺序已满\n");
        return 0;
    }
    L->data[L->length] = e;
    L->length++;    //一旦就插入成功，长度相应+1
    return 1;   //表示添加成功 —— 让使用者指导操作是否成功，便于定位等
}


//遍历顺序表
void listElem(SeqList *L)
{
    for (int i=0; i<L->length; i++)
    {
        printf("%d ",L->data[i]);
    }
    printf("\n");
}


//插入元素
int insertElem(SeqList *L, int pos, ElemType e)
{
    if (pos <= L->length)
    {
        for (int i=L->length-1; i>=pos-1; i--)
        {
            L->data[i+1] = L->data[i];  //从后往前依次后移一位
        }
        L->data[pos-1] = e;
        L->length++;
    }
    return 1;
}


//删除元素
int deleteElem(SeqList *L, int pos, ElemType *e)
{
    *e = L->data[pos-1];
    if (pos < L->length)
    {
        for (int i=pos; i<L->length; i++)
        {
            L->data[i-1] = L->data[i];  //从后往前依次覆盖
        }
    }
    L->length--;
    return 1;
}


//查找
int findElem(SeqList *L, ElemType e)
{
    for (int i=0; i<L->length; i++)
    {
        if (L->data[i]==e)
        {
            return i+1;
        }
    }
    return 0;
}


//重新定义一个动态的结构体动态地分配内存
typedef struct 
{
    ElemType *data; //改为指针
    int length;
} SeqList_v;

//动态初始化函数
SeqList_v* initList_v()
{
    SeqList_v *L = (SeqList_v*)malloc(sizeof(SeqList_v));
    L->data = (ElemType*)malloc(sizeof(ElemType) * MaxSize);
    L->length = 0;
    return L;
}


int main(){
    SeqList list;
    initList(&list);
    cout<<"顺序表初始化成功！"<<endl;
    cout<<"当前长度: "<<list.length<<endl;
    return 0;
}
