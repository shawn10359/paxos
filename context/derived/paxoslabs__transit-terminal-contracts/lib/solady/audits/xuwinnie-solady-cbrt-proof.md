# xuwinnie-solady-cbrt-proof

[Original PDF](<../../../../../../paxoslabs__transit-terminal-contracts/lib/solady/audits/xuwinnie-solady-cbrt-proof.pdf>)

Text is arranged by PDF page. Fixed-width blocks preserve columns and source line breaks. The mathematical-notation blocks transcribe expressions absent from the text layer; floor(x) denotes floor brackets. Printed values and expressions are retained. Page images preserve the original notation.

## Page 1

```text
Solady cbrt & cbrtWad Audit Report
2024-07-31




About
https://solady.org/

https://xuwinnie.review/


Scope
https://github.com/Vectorized/solady/blob/43f9d49815c8126d92771b26bd9bdbe2dbea87a5/src/u
tils/FixedPointMathLib.sol

Function cbrt

Function cbrtWad


Proof
Correctness of cbrt
The input    is an integer satisfying              , let        , we will prove the output is equal to
  .

For          , We manually verify the output is valid.



The first part of the code gives an initial guess of , we name it .

For each        , there exists unique integers    , such that                            , where


Then




We can prove
```

### Mathematical notation

```text
Correctness of cbrt:
Input: integer u, 0 <= u < 2^256. Let r = cube_root(u).
Output claimed: floor(r). For u < 2^14, the report states manual verification.
For u > 0: 2^(24k+4i) <= u < 2^(24k+4(i+1)), i = 0,1,...,5.
Initial guess a:
 i=0: 2^(8k)   * 15/7
 i=1: 2^(8k)   * 30/7
 i=2: 2^(8k+2) * 15/5
 i=3: 2^(8k+2) * 30/5
 i=4: 2^(8k+5) * 15/6
 i=5: 2^(8k+5) * 30/6
```

![PDF page 1: original notation and status marks](<xuwinnie-solady-cbrt-proof.pages/page-01.png>)

## Page 2

```text
The next part of the code iteratively improves the guess. Sequence                          is introduced, where

           and

(It's easy to prove   will not overflow and             will not be zero)

Then we have




And




From (3), for         , we have




We introduce another sequence                 , let                      and

Lemma 1:

Proof: Let                , then                   ,                        , from (1) we know
                                   .

let                   ,                                    , we can see            is decreasing on         and
increasing on              , with the minimum value of                         .

So                                                                                                                 ,
and                                    for             . Specifically,                                                  .
So

Lemma 2: There exists an integer , such that                             and

Proof: We prove by contradiction. If not, recall (4), we know                      to   are all equal or greater than
       .

From (2), we have




Then

Recall (2), we have                          , and if                          , then




So               , which contradicts Lemma 1.

Lemma 3: If                             , then
```

### Mathematical notation

```text
(1) 0.595213 < (a-1)/r < floor(a)/r <= a/r < 2.142858

a_0 = floor(a)
a_(n+1) = floor((floor(u/a_n^2)+2a_n)/3)
The report states that a_n^2 does not overflow and a_n is not zero.
(2) a_(n+1) <= (u/a_n^2+2a_n)/3
(3) a_(n+1) >= (floor(u/a_n^2)+2a_n)/3 - 2/3
             > ((u/a_n^2-1)+2a_n)/3 - 2/3
             = (u/a_n^2+2a_n)/3 - 1
(4) For n>0: a_n > (u/a_(n-1)^2+2a_(n-1))/3 - 1 >= r-1

b_0 = a_0 = floor(a); b_(n+1) = (u/b_n^2+2b_n)/3
Lemma 1: b_7 < r+1
c_n = (b_n-r)/r; c_0 = floor(a)/r - 1
c_(n+1) = c_n^2(2c_n+3)/(3(c_n+1)^2)
From (1): -0.404787 < c_0 < 1.142858
f(x) = x^2(2x+3)/(3(x+1)^2)
f'(x) = (2/3)(1-1/(x+1)^3)
f decreases on (-1,0), increases on (0,+infinity), minimum f(0)=0.
0 <= c_1 < max(f(-0.404787),f(1.142858))
         < max(0.337687,0.501164) = 0.501164
0 <= c_n < f_(n-1)(0.501146), n>=2
c_7 < f_6(0.501164) < 1.443599*10^(-28)
b_7 = r+c_7*r < r+1.443599*10^(-28)*2^(256/3)
              < r+0.007037 < r+1

Lemma 2: there is an integer s, 1<=s<=7, with r-1<a_s<r+1.
Contradiction assumption: a_1,...,a_7 >= r+1.
(5) a_(n+1)-a_n <= (u/a_n^2+2a_n)/3 - a_n
                 = (r^3/a_n^2-a_n)/3 < 0
Then a_1>a_2>...>a_7>=r+1.
b_1>=a_1>=r+1. If b_n>=a_n>=r+1, then
 b_(n+1)=(u/b_n^2+2b_n)/3 >= (u/a_n^2+2a_n)/3 >= a_(n+1)>=r+1.
So b_7>=r+1, contradicting Lemma 1.
Lemma 3: if r-1<a_s<r+1, then r-1<a_(s+1)<r+1.
```

![PDF page 2: original notation and status marks](<xuwinnie-solady-cbrt-proof.pages/page-02.png>)

## Page 3

```text
Proof: If       is an integer, then                           . Otherwise,        is either     or           . Recall (4), we
only need to prove

When                     , from (2) we have




Since           and               are both integers,

When                           , we know             , similar to (5) we have



From the above three lemmas, we know that                         is either       or           . At the final step, when
            ,                  , the output is    ; when                      ,                      , the final output is




Correctness of cbrtWad
The input        is an integer satisfying                            , let                     , we will prove the output is
equal to        .


Let     be an integer such that                                    , then                                .


We define           as                               , then we consider both           and    as functions of . We have
                          ,                , noting that                                                           , and

                     holds for                                , we have




We know                  . We also have




Combining (1) and (2), we have



So    is either           or          .

After obtaining , the code introduces another                     to differentiate between the two cases.




(We can verify                     so it will not overflow)

let                                         , then
```

### Mathematical notation

```text
Lemma 3 proof:
If r is integral: a_(s+1)=a_s=r.
Otherwise a_s is floor(r) or floor(r)+1.
When a_s=floor(r), writing q=floor(r), the displayed bound is:
 a_(s+1) <= (u/q^2+2q)/3
          < ((q+1)^3/q^2+2q)/3
          = q+1+1/q+1/(3q^2)
          <= q+1+1/2^14+1/(3*2^28) < q+2.
Since a_(s+1) and q+2 are integral: a_(s+1)<=q+1<r+1.
When a_s=q+1>r: a_(s+1)<a_s<r+1, similarly to (5).
The three lemmas give a_7 in {q,q+1}.
For a_7=q: u/q^2>=q; output=q.
For a_7=q+1: u/(q+1)^2<q+1; output=q+1-1=q.

Correctness of cbrtWad:
Input: integer v, 2^256/10^36 < v < 2^256.
s=10^12*cube_root(v); output claimed: floor(s).
Integer n: n^3<=v<(n+1)^3.
b=floor((floor(10^12*v/(n+1)^2)+2*10^12*(n+1))/3)
c=(10^12*v/(n+1)^2+2*10^12*(n+1))/3
c'(v)=10^12/(3(n+1)^2); s'(v)=10^12/(3v^(2/3))
c((n+1)^3)=s((n+1)^3)=10^12(n+1)
c'(v)<s'(v), for n^3<=v<(n+1)^3.
(1) 0<c-s<=c(n^3)-s(n^3)=10^12*(3n+2)/(3(n+1)^2)<10^12/(n+1)<1
b<=c
(2) b >= (floor(10^12*v/(n+1)^2)+2*10^12*(n+1))/3 - 2/3
      > ((10^12*v/(n+1)^2-1)+2*10^12*(n+1))/3 - 2/3 = c-1
(3) s-1<b<s+1, so b is floor(s) or floor(s)+1.
p = v,       if 2^249<=v<2^256
    v*10^2,  if 2^229<=v<2^249
    v*10^8,  if 2^199<=v<2^229
    v*10^17, if 2^256/10^36<=v<2^199
The report states p<2^256, so it does not overflow.
b=s+r=10^12*cube_root(v)+r
b^3=10^36*v+3*10^24*v^(2/3)*r+3*10^12*v^(1/3)*r^2+r^3
```

![PDF page 3: original notation and status marks](<xuwinnie-solady-cbrt-proof.pages/page-03.png>)

## Page 4

```text
Let                                         , we can prove




Noting   is an integer and               , from (4) we have




When        , it's not hard to prove   , similarly
```

### Mathematical notation

```text
beta=3*10^24*v^(2/3)*r+3*10^12*v^(1/3)*r^2+r^3
(4) abs(beta)/p
    = abs(3*10^24*v^(2/3)*r+3*10^12*v^(1/3)*r^2+r^3)/p
    <= (3.1*10^24*abs(v^(2/3)))/p < 0.354499
beta is an integer; b^3 is congruent to beta modulo p.
b=floor(s)+1 => r>0 => beta>0 => mod(b^3,p)=beta
 => 0<mod(b^3,p)<p/2 => output is floor(s).
When r<0, the report states beta<0. The printed final expression is:
b=floor(s) => r<=0 => beta<=0
 => mod(b^3,p)=0 or mod(b^3,p)=1+beta>p/2
 => output is floor(s)+1-1=floor(s).
```

![PDF page 4: original notation and status marks](<xuwinnie-solady-cbrt-proof.pages/page-04.png>)
