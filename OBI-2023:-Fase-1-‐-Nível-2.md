## Lençol

Há dois casos a serem considerados. O primeiro caso consiste em avaliar se é possível recortar o lençol a partir de apenas um dos dois pedaços de tecido. Se ambas as dimensões de um dos pedaços forem maiores ou iguais a $A$ e $B$, a resposta será `S`. Atenção: é preciso considerar uma possível rotação do pedaço, ou seja, se considerarmos o pedaço $A_1 \times B_1$, é preciso avaliar também $B_1\times A_1$.

No segundo caso é preciso costurar os dois pedaços antes de fazer o corte. Se fixarmos o primeiro pedaço na orientação $A_1\times B_1$, há quatro
costuras possíveis:

1. unir $A_2\times B_2$ à direita de $A_1\times B_1$;
1. unir $B_2\times A_2$ à direita de $A_1\times B_1$;
1. unir $A_2\times B_2$ acima de $A_1\times B_1$;
1. unir $B_2\times A_2$ acima de $A_1\times B_1$.

Ao costurar os dois pedaços, uma das dimensões se tornará a soma dos lados correspondentes e a outra dimensão poderá ter, no máximo, tamanho igual ao menor dos tamanhos entre os lados correspondentes. Por exemplo, na primeira costura, obteremos um pedaço de tecido com base igual a $A_1 + A_2$, e cuja altura será igual a $\min(B_1, B_2)$. 

Se algum dos quatro pedaços resultantes puder se recortado para formar o lençol, a resposta será `S`; caso contrário, a resposta será `N`. Esta solução tem complexidade $O(1)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int ok(int b, int h, int A, int B)
{
    return (A <= b && B <= h) || (A <= h && B <= b);
}

int min(int a, int b)
{
    return a <= b ? a : b;
}

int main()
{
    int A1, B1, A2, B2, A, B;
    scanf("%d %d %d %d %d %d", &A1, &B1, &A2, &B2, &A, &B);

    if (ok(A1, B1, A, B) || ok(A2, B2, A, B) ||   // Uma folha é suficiente
        ok(A1 + A2, min(B1, B2), A, B) ||         // Primeira fixa, segunda à direita
        ok(A1 + B2, min(B1, A2), A, B) ||         // Primeira fixa, segunda à direita rotacionada
        ok(min(A1, A2), B1 + B2, A, B) ||         // Primeira fixa, segunda acima
        ok(min(A1, B2), B1 + A2, A, B))           // Primeira fixa, segunda acima rotacionada
    {                                                  
        printf("S\n");
    } else
    {
        printf("N\n");
    }

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

bool ok(int b, int h, int A, int B)
{
    return (A <= b and B <= h) or (A <= h and B <= b);
}

auto solve(int A1, int B1, int A2, int B2, int A, int B)
{
    return ok(A1, B1, A, B) or ok(A2, B2, A, B)   // Uma folha é suficiente
        or ok(A1 + A2, min(B1, B2), A, B)         // Primeira fixa, segunda à direita
        or ok(A1 + B2, min(B1, A2), A, B)         // Primeira fixa, segunda à direita rotacionada
        or ok(min(A1, A2), B1 + B2, A, B)         // Primeira fixa, segunda acima
        or ok(min(A1, B2), B1 + A2, A, B);        // Primeira fixa, segunda acima rotacionada
}

int main()
{
    int A1, B1, A2, B2, A, B;
    cin >> A1 >> B1 >> A2 >> B2 >> A >> B;

    cout << (solve(A1, B1, A2, B2, A, B) ? 'S' : 'N') << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```python
def ok(b, h, A, B):
    return (A <= b and B <= h) or (A <= h and B <= b)


def solve(A1, B1, A2, B2, A, B):
    return any([ok(A1, B1, A, B), ok(A2, B2, A, B),     # Uma folha é suficiente
        ok(A1 + A2, min(B1, B2), A, B),                 # Primeira fixa, segunda à direita
        ok(A1 + B2, min(B1, A2), A, B),                 # Primeira fixa, segunda à direita rotacionada
        ok(min(A1, A2), B1 + B2, A, B),                 # Primeira fixa, segunda acima
        ok(min(A1, B2), B1 + A2, A, B)])                # Primeira fixa, segunda acima rotacionada


if __name__ == '__main__':
    A1, B1, A2, B2, A, B = map(int, input().split())

    if solve(A1, B1, A2, B2, A, B):
        print('S')
    else:
        print('N')
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;

public class Main
{
    private static boolean ok(int b, int h, int A, int B)
    {
        return ((A <= b) && (B <= h)) || ((A <= h) && (B <= b));
    }

    private static int min(int a, int b)
    {
        if (a <= b)
            return a;

        return b;
    }

    private static boolean solve(int A1, int B1, int A2, int B2, int A, int B)
    {
        return ok(A1, B1, A, B) || ok(A2, B2, A, B)   // Uma folha é suficiente
            || ok(A1 + A2, min(B1, B2), A, B)         // Primeira fixa, segunda à direita
            || ok(A1 + B2, min(B1, A2), A, B)         // Primeira fixa, segunda à direita rotacionada
            || ok(min(A1, A2), B1 + B2, A, B)         // Primeira fixa, segunda acima
            || ok(min(A1, B2), B1 + A2, A, B);        // Primeira fixa, segunda acima rotacionada
    }

    public static void main(String[] args)
    {
        Scanner scanner = new Scanner(System.in);

        int A1 = scanner.nextInt();
        int B1 = scanner.nextInt();
        int A2 = scanner.nextInt();
        int B2 = scanner.nextInt();
        int A = scanner.nextInt();
        int B = scanner.nextInt();

        if (solve(A1, B1, A2, B2, A, B))
        {
            System.out.println('S');
        } else
        {
            System.out.println('N');
        }
    }
}
```
</details>

## Tiro ao Alvo

Há duas possíveis soluções para este problema. A primeira delas consiste em um algoritmo _online_ que, para cada tiro, identifica sua pontuação antes de avaliar o próximo tiro. Os raios dos círculos já são informados na entrada em ordem crescente, mas para evitar o uso de variáveis em ponto flutuante, é preciso pré-processar a sequência de raios $r_k$ para obter uma nova sequência $s_k$ tal que $s_k = r_k^2$. 

Agora, se o tiro atingiu o ponto $(x, y)$, sua pontuação pode ser obtida por meio de uma busca binária do valor $x^2 + y^2$ na sequência $s_k$. Se $j$ é o índice do menor elemento de $s_k$ tal que $s_j \geq x^2 + y^2$, então este tiro vale $C - j - 1$ pontos. São $O(T)$ tiros e cada um pode ser processado em $O(\log\ C)$, então esta solução em complexidade $O(T\ \log\ C)$. Ela está implementada no código C++ abaixo.

Uma segunda solução pode ser obtida por meio de um algoritmo _offline_ no qual os tiros serão pré-processados, todos de uma vez, e as pontuações serão obtidas em ordem distinta da entrada. Além da geração da sequência $s_k$, é preciso gerar uma sequência $d_k$, em ordem não-decrescente, das distâncias ao quadrado de cada tiro em relação à origem, isto é, para cada $j = 1, 2, \ldots, T$, existe um $i\in [1, T]$ tal que
$d_j = x_i^2 + y_i^2$. Agora, para cada elemento $d_i$ da sequência $d_k$, ele deve ser confrontado com o primeiro elemento $s_j$ da sequência $s_k$:

1. se $d_i \leq s_j$, então o tiro associado a $d_i$ vale $|s_k|$ pontos - avance para o elemento $d_{i + 1}$, se existir;
2. caso contrário, remova $s_j$ da sequência $s_k$ e reavalie $d_i$.

A ordenação da sequência $d_k$ pode ser feita em $O(T\ \log\ T)$ e o processamento dos tiros tem complexidade $O(T + C)$, portanto esta solução tem complexidade $O(C + T\ \log\ T)$. Ele está implementada no código C abaixo.


<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>
#include <stdlib.h>

int compare(const void* a, const void* b)
{
    const long long *x = (const long long *) a, *y = (const long long *) b;

    if (*x < *y)
        return -1;
    else if (*x > *y)
        return 1;
    else
        return 0;
}

int main()
{
    int C, T;
    scanf("%d %d", &C, &T);

    long long rs[C];

    for (int i = 0; i < C; ++i)
    {
        long long r;
        scanf("%lld", &r);

        rs[i] = r*r;
    }

    long long ds[T];

    for (int i = 0; i < T; ++i)
    {
        long long x, y;
        scanf("%lld %lld", &x, &y);

        ds[i] = x*x + y*y;
    }

    qsort(ds, T, sizeof(long long), compare);

    long long ans = 0;
    int j = 0;

    for (int i = 0; i < T; ++i)
    {
        while (j < C && rs[j] < ds[i])
            ++j;
        
        ans += (C - j);
    }

    printf("%lld\n", ans);

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
using ii = pair<ll, ll>;

auto solve(int C, const vector<ll>& rs, const vector<ii>& ts)
{
    ll ans = 0;

    for (auto [x, y] : ts)
    {
        auto it = lower_bound(rs.begin(), rs.end(), x*x + y*y);
        ans += C - (it - rs.begin());
    }

    return ans;
}

int main()
{
    ios::sync_with_stdio(false);

    int C, T;
    cin >> C >> T;

    vector<ll> rs(C);

    for (auto& r : rs)
    {
        cin >> r;
        r *= r;
    }

    vector<ii> ts(T);

    for (auto& [x, y] : ts)
        cin >> x >> y;

    cout << solve(C, rs, ts) << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```Python
C, T = map(int, input().split())

rs = []

for _ in range(C):
    rs.append(int(input()))

rs = [x**2 for x in rs[::-1]]
ts = []

for _ in range(T):
    x, y = map(int, input().split())
    ts.append(x**2 + y**2)

ans = 0

for t in sorted(ts):
    while rs and rs[-1] < t:
        rs.pop()

    ans += len(rs)

print(ans)
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Arrays;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int C = scanner.nextInt();
        int T = scanner.nextInt();

        long[] rs = new long[C];

        for (int i = 0; i < C; ++i) {
            long r = scanner.nextLong();
            rs[i] = r*r;
        }

        long[] ts = new long[T];

        for (int i = 0; i < T; ++i) {
            long x = scanner.nextLong();
            long y = scanner.nextLong();
            ts[i] = x*x + y*y;
        }

        Arrays.sort(ts);
        long ans = 0;
        int j = 0;

        for (int i = 0; i < T; ++i) {
            while (j < C && rs[j] < ts[i])
                j += 1;

            ans += C - j;
        }

        System.out.println(ans);
    }
}
```
</details>
