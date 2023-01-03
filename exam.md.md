[CPE題目](https://cpe.cse.nsysu.edu.tw/cpe/file/attendance/problemPdf/11000.pdf)
```
11000 Bee
In Africa there is a very special species of bee. Every year, the female bees of such species give birth
to one male bee, while the male bees give birth to one male bee and one female bee, and then they die!
Now scientists have accidentally found one “magical female bee” of such special species to the effect
that she is immortal, but still able to give birth once a year as all the other female bees. The scientists
would like to know how many bees there will be after N years. Please write a program that helps them
find the number of male bees and the total number of all bees after N years.
Input
Each line of input contains an integer N (≥ 0). Input ends with a case where N = −1. (This case
should NOT be processed.)
Output
Each line of output should have two numbers, the first one being the number of male bees after N
years, and the second one being the total number of bees after N years. (The two numbers will not
exceed 2
32.)
Sample Input
1
3
-1
Sample Output
1 2
4 7
```
暴力法:此為原創程式碼
```
#include <iostream>
using namespace std;

int main()
{
  int female_bees[2] = {0, 0};
  int male_bees[2] = {0, 0};
  int n_years;

  // first input
  cin >> n_years;

  while (n_years != -1)
  {
    for (int i = 0; i < n_years; i++)
    {
      // update
      male_bees[1] = male_bees[0];
      female_bees[1] = female_bees[0];

      // birth
      male_bees[0] = male_bees[1] + female_bees[1] + 1;
      female_bees[0] = male_bees[1];
    }

    // output
    cout << male_bees[0] << " " << male_bees[0] + female_bees[0] + 1 << endl;

    // reset
    male_bees[0] = 0;
    female_bees[0] = 0;

    // next input
    cin >> n_years;
  }

  return 0;
}
```
***
其他解法:[不是原創](https://blog.csdn.net/MIKASA3/article/details/47344393)
```
#include<iostream>
#include<math.h>
using namespace std;
 
int main()
{
    int n,i;
    cin>>n;
    while(n>-1)
    {
        long long a=1,b=0,c,d;
        for(i=0;i<n;++i)
        {
            c=1+b;
            d=a+b;
            a=c;
            b=d;
        }
        cout<<b<<" "<<a+b<<endl;
        cin>>n;
    }
    return 0;
}
```
