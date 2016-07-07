#include<stdio.h>
int main()
{
int a;
clrscr();
printf("enter the number");
scanf("%d",&a);
if(a<0)
pritf("the given number is positive");
else if(a>0)
printf("negative");
else
printf("zero");
getch();
return 0;
}
