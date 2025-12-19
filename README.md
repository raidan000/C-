#include <iostream>
#include <cmath>
#include <string>
using namespace std;
int main(){
string v;
cout <<"[1]=clock  |\n[2]=comput | \n[3]=matar  | \n[4]=cmath  |"<<endl;
cout <<"++++++++++++++++++++++++++++++++++\n";
getline(cin,v);

if(v=="1")
{int b,g,l;
cout << "welcome to in clock" << endl;
cout<<"What time is it";
cin>>b;
cout << "How many minutes" << endl;
cin>>g;
for(;;)
for(int o=b;o<=12;o++)
 for(int k=g;k<=60;k++)
   for (int i = 0; i <=59; i++)
     for (int j = 0; j <=60; j++)
      for(int m=0 ;m<=750;m++)
   //for(int o=0;o<=;o++)
    {

       cout <<o<<":\t"<<k<< " :\t " <<i<<":\t"<<j<<endl;

   }
   return 0;}
else if (v=="2")
    {
    cout<<"welcom in th comupt"<<endl;
float g,h,a;
char k;
for(;;)
{
{cout<<"entar numbar =";}
{cin>>h;}
{cout<<"type pressing =";}
{cin>>k;}
{cout<<"entar numbar =";}
{cin>>g;}

    if(k=='a')
        {cout<<"="<<h+g<<endl;}
    else if(k=='b')
        {cout<<"="<<h-g<<endl;}
    else if(k=='c')
        {cout <<"="<<h*g<< endl;}
    else if(k=='g')
        {cout<<"="<<h/g<<endl;}
   return 0;    }
}
else if(v=="3")
{
 int v=0,a,b,c,d,m;
 
 cout<<"welcome in the matar"<<endl;
for (;;)
{
    cin>>a>>b>>c>>d;
    
    cout<<"\n"<<a<<"\t"<<b<<"\t"<<c<<"\t"<<d<<"\t";
    v+=m;

if(a>=100)
     {m=a*b/100;}
else if(a<=99)
     m=b;
     {cout<<m;}
cout <<"\t"<<v+m<<endl;
}}

else if(v=="4")
{

int r,c=30;
cout<<"welcome in the laibary cmath"<<endl;
cin>>r;
cout<<sin(r)<<endl;
cout<<cos(r)<<endl;
cout<<tan(r)<<endl;
cout<<sqrt(r)<<endl;
cout<<log(r)<<endl;
cout<<abs(r)<<endl;
cout<<fmod(r,c)<<endl;
return 0;
}
    return 0;
    }
