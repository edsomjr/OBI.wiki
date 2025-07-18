## Chocolate

O problema consiste em determinar o menor número $k$ de divisões da barra de chocolate tal que cada
pedaço tenha lado menor ou igual a 2 cm. Para cada divisão feita, um pedaço gera 4 novos pedaços, de modo
que a resposta do problema será igual a $4k$.

Há duas formas de se determinar o valor de $k$. A primeira maneira é simular as divisões sucessivas, até
que o resultado da divisão seja estritamente menor do que 2. Esta solução tem complexidade $O(\log N)$
(veja a solução Python).

Outra forma é observar que $k = \log_2 N$ e usar a função `log2()`, disponível na biblioteca `math.h` da
linguagem C ou na biblioteca `cmath` da linguagem C++. Esta solução tem complexidade $O(1)$, assumindo
que tais funções consigam computar $\log_2 N$ em $O(1)$ (veja a solução em C++).

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int N;
    scanf("%d", &N);

    int _2k = 1, ans = 1;

    while (2 * _2k <= N)
    {
        _2k *= 2;
        ans *= 4;
    }

    printf("%d\n", ans);

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

auto solve(int N)
{
    int k = (int) floor(log2(N));

    return 1 << (2*k);
}

int main()
{
    int N;
    cin >> N;

    cout << solve(N) << '\n';

    return 0;
}
```
</details>https://github.com/edsomjr/OBI/wiki/OBI-2012:-Fase-2-%E2%80%90-N%C3%ADvel-J%C3%B9nior#tira-teima

<details>
    <summary><b>Solução em Python</b></summary>

```Python
N = int(input())
ans = 1

while N >= 2:
    N /= 2
    ans *= 4

print(ans)
```
</details>

<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;

public class solution {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int N = scanner.nextInt();
        int ans = 1, pot = 1;

        while (2*pot <= N)
        {
            ans *= 4;
            pot *= 2;
        }

        System.out.println(ans);
    }
}
```
</details>

## Tira-teima

Para resolver o problema basta determinar se a bola caiu dentro ou fora da quadra, o que equivale a 
verificar as condições $X\in[0, 432]$ e $Y\in[0,468]$. Nas linguagens de programação tradicionais, isto
por se feio por meio de uma condicional (por exemplo, `if-else`) cuja condição é formada pela conjunção
(__e__ lógico) de quatro desigualdades:

1. $0\leq X$
1. $X\leq 432$
1. $0\leq Y$
1. $Y\leq 468$

Esta solução tem complexidade $O(1)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int X, Y;
    scanf("%d %d", &X, &Y);

    if (0 <= X && X <= 432 && 0 <= Y && Y <= 468)
        printf("dentro\n");
    else
        printf("fora\n");

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

auto solve(int X, int Y)
{
    return 0 <= X and X <= 432 and 0 <= Y and Y <= 468 ? "dentro" : "fora";
}

int main()
{
    int X, Y;
    cin >> X >> Y;

    cout << solve(X, Y) << '\n';

    return 0;
}
```
</details>

<details>
    <summary><b>Solução em Python</b></summary>

```Python
X, Y = map(int, input().split())

if 0 <= X and X <= 432 and 0 <= Y and Y <= 468:
    print("dentro");
else:
    print("fora");
```
</details>

<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;

public class solution {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int X = scanner.nextInt();
        int Y = scanner.nextInt();

        if (0 <= X && X <= 432 && 0 <= Y && Y <= 468)
            System.out.println("dentro");
        else
            System.out.println("fora");
    }
}
```
</details>

## Receita de Bolo

De acordo com a receita apresentada, a quantidade de farinha é suficiente para fazer $A/2$ bolos,
os ovos $B/3$ bolos e o leite $C/5$ bolos. Assim, a quantidade de bolos que podem ser feitos com os
três ingredientes é dada pelo menor dentre estes três valores.

Linguagens como C++, Python e Java já disponibilizam, em sua API padrão, uma função para determinar o
mínimo entre dois números. A linguagem C não tem função equivalente em sua biblioteca padrão, mas ela
pode ser implementada da seguinte forma:

```c
int min(int x, int y)
{
    return x <= y ? x : y;
}
```

Esta solução tem complexidade $O(1)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int min(int x, int y)
{
    return x <= y ? x : y;
}

int main()
{
    int A, B, C;
    scanf("%d %d %d", &A, &B, &C);

    int ans = min(A / 2, min(B / 3, C / 5));

    printf("%d\n", ans);

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

auto solve(int A, int B, int C)
{
    return min({ A/2, B/3, C/5 });
}

int main()
{
    int A, B, C;
    cin >> A >> B >> C;

    cout << solve(A, B, C) << '\n';

    return 0;
}
```
</details>

<details>
    <summary><b>Solução em Python</b></summary>

```Python
A, B, C = map(int, input().split())
print(min([A//2, B//3, C//5]))
```
</details>

<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;

public class solution {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int A = scanner.nextInt();
        int B = scanner.nextInt();
        int C = scanner.nextInt();

        int ans = Math.min(A/2, Math.min(B/3, C/5));

        System.out.println(ans);
    }
}
```
</details>
