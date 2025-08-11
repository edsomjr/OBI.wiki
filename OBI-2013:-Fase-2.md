## Volume da TV

A solução do problema consiste em simular as ações de Bruno. Sendo $V$ o volume inicial da TV, Bruno ou aumenta ($a_i > 0$) ou diminui ($a_i < 0$) o volume da TV. Desse modo, a operação básica é o incremento
do volume atual em $a_i$ unidades. Porém, dois cuidados devem ser tomados:

1. o volume não pode exceder 100 unidades;
2. o valor mínimo para o volume é igual a zero.

Como são $T$ ações, esta solução tem complexidade $O(T)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int V, T;
    scanf("%d %d", &V, &T);

    while (T--)
    {
        int A;
        scanf("%d", &A);

        V += A;

        if (V > 100)
            V = 100;

        if (V < 0)
            V = 0;
    }

    printf("%d\n", V);

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

auto solve(int V, const vector<int>& as)
{
    for (auto a : as)
        V = max(0, min(V + a, 100));

    return V;
}

int main()
{
    ios::sync_with_stdio(false);

    int V, T;
    cin >> V >> T;

    vector<int> as(T);

    for (auto& a : as)
        cin >> a;

    cout << solve(V, as) << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```Python
V, T = map(int, input().split())
As = map(int, input().split())

for A in As:
    V = max(0, min(V + A, 100))

print(V)
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;

public class solution {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int V = scanner.nextInt();
        int T = scanner.nextInt();

        for (int i = 0; i < T; ++i) {
            int A = scanner.nextInt();

            V += A;

            if (V > 100)
                V = 100;

            if (V < 0)
                V = 0;
        }

        System.out.println(V);
    }
}
```
</details>

## Soma de Frações

Uma maneira de se somar as frações $\frac{a}{b}$ e $\frac{c}{d}$ é observar que o produto $bd$ é um candidato a denominador comum (não necessariamente menor). Assim,

$$
\frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd}
$$

A fração resultante não é, necessariamente, irredutível, de modo que é necessário computar o máximo divisor comum $g$ entre $ad + bc$ e $bd$. A fração irredutível, que será a resposta do problema, será dada por

$$
\frac{p}{q} = \frac{\frac{ad + bc}{g}}{\frac{bd}{g}}
$$

Esta solução tem complexidade $O(\log M)$, onde $M = \max(ad + bc, bd)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int gcd(int a, int b)
{
    return b ? gcd(b, a % b) : a;
}

int main()
{
    int a, b, c, d;
    scanf("%d %d %d %d", &a, &b, &c, &d);

    int p = a*d + b*c;
    int q = b*d;
    int g = gcd(p, q);

    printf("%d %d\n", p/g, q/g);

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

int main()
{
    int a, b, c, d;
    cin >> a >> b >> c >> d;

    int p = a*d + b*c;
    int q = b*d;
    int g = gcd(p, q);

    cout << p/g << ' ' << q/g << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```Python
from math import gcd

a, b, c, d = map(int, input().split())

p = a*d + b*c
q = b*d
g = gcd(p, q)

print(f'{p//g} {q//g}')
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;
import java.math.BigInteger;

public class solution {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int a = scanner.nextInt();
        int b = scanner.nextInt();
        int c = scanner.nextInt();
        int d = scanner.nextInt();

        BigInteger p = BigInteger.valueOf(a*d + b*c);
        BigInteger q = BigInteger.valueOf(b*d);
        BigInteger g = p.gcd(q);

        p = p.divide(g);
        q = q.divide(g);

        System.out.println(p.toString() + " " + q.toString());
    }
}
```
</details>