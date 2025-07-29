## Álbum de fotos

O problema consiste em determinar se é possível colar ambas as fotos na página dada. Para determinar a solução, é preciso considerar quatro cenários possíveis:

1. colocar as duas fotos uma sobre a outra, ambas em modo retrato;
1. colocar as duas fotos uma sobre a outra, a primeira em modo retrato, a segunda em modo paisagem;
1. colocar as duas fotos uma ao lado da outra, ambas em modo retrato;
1. colocar as duas fotos uma ao lado da outra, a primeira em modo retrato, a segunda em modo paisagem.

Se $L_1, H_1$ são as dimensões da primeira foto, $L_2, H_2$ as dimensões da segunda foto e $X, Y$ as dimensões da página, os cenários acima podem ser traduzidas nas seguintes expressões, quando confrontados com a página disponível:

1. $\max(L_1, L_2)\leq X, H_1 + H_2\leq Y$;
1. $\max(L_1, H_2)\leq X, H_1 + L_2\leq Y$;
1. $L_1 + L_2\leq X, \max(H_1, H_2)\leq Y$;
1. $L_1 + H_2\leq X, \max(H_1, L_2)\leq Y$.

Estas condições não consideram uma possível rotação da página, então de fato há mais quatro condições a serem verificadas, trocando as posições de $X$ e $Y$ nas quatro já apresentadas. 

Se uma destas condições for verdadeira, a resposta será `S`; caso contrário, a resposta será `N`. Esta solução tem complexidade $O(1)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int fit(int A, int B, int H, int W)
{
    return (A <= H && B <= W) || (A <= W && B <= H);
}

int max(int a, int b)
{
    return a > b ? a : b;
}

int main()
{
    int X, Y, L1, H1, L2, H2;
    scanf("%d %d %d %d %d %d", &X, &Y, &L1, &H1, &L2, &H2);
    
    if (fit(L1 + L2, max(H1, H2), X, Y) || fit(L1 + H2, max(H1, L2), X, Y) ||
        fit(H1 + L2, max(L1, H2), X, Y) || fit(H1 + H2, max(L1, L2), X, Y))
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

bool fit(int A, int B, int H, int W)
{
    return (A <= H and B <= W) or (A <= W and B <= H);
}

auto solve(int L1, int H1, int L2, int H2, int X, int Y)
{
    return fit(L1 + L2, max(H1, H2), X, Y) or
           fit(L1 + H2, max(H1, L2), X, Y) or
           fit(H1 + L2, max(L1, H2), X, Y) or
           fit(H1 + H2, max(L1, L2), X, Y) ? 'S' : 'N';
}

int main()
{
    int X, Y, L1, H1, L2, H2;
    cin >> X >> Y >> L1 >> H1 >> L2 >> H2;
    
    cout << solve(L1, H1, L2, H2, X, Y) << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```python
def fit(A, B, H, W):
    return (A <= H and B <= W) or (A <= W and B <= H);


X, Y = map(int, input().split())
L1, H1 = map(int, input().split())
L2, H2 = map(int, input().split())

ok = fit(L1 + L2, max(H1, H2), X, Y) or fit(L1 + H2, max(H1, L2), X, Y) or fit(H1 + L2, max(L1, H2), X, Y) or fit(H1 + H2, max(L1, L2), X, Y)

if ok:
    print('S')
else:
    print('N')
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;

public class solution {
    public static boolean fit(int A, int B, int H, int W) {
        return (A <= H && B <= W) || (A <= W && B <= H);
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int X = scanner.nextInt();
        int Y = scanner.nextInt();
        int L1 = scanner.nextInt();
        int H1 = scanner.nextInt();
        int L2 = scanner.nextInt();
        int H2 = scanner.nextInt();

        if (fit(L1 + L2, Math.max(H1, H2), X, Y) || fit(L1 + H2, Math.max(H1, L2), X, Y) ||
            fit(H1 + L2, Math.max(L1, H2), X, Y) || fit(H1 + H2, Math.max(L1, L2), X, Y))
        {
            System.out.println("S");
        } else
        {
            System.out.println("N");
        }
    }
}
```
</details>

## Soma das casas

Dado o valor máximo de $N$, uma solução que, para cada casa $i$, avaliasse a soma $C_i + C_j$ para todo
$j\in [i + 1, N]$ teria complexidade $O(N^2)$ e veredito TLE.

O texto do problema nos garante que $C_i < C_j$ se $i < j$, ou seja, os números das casas estão em ordem
crescente. Sejam $L, R$ dois inteiros que indicam, a cada etapa da solução, um par de casas distintas. Assuma que, inicialmente, temos $L = 1$ e $R = N$. Pela tricotomia dos números inteiros temos três cenários possíveis:

1. $C_L + C_R = K$
2. $C_L + C_R < K$
3. $C_L + C_R > K$

No primeiro caso, $A = L$ e $B = R$ é a solução do problema. No segundo caso, como a sequência dos números das casas está em ordem crescente, para aumentar a soma dos números casas indicadas por $L$ e $R$ é preciso incrementar $L$, de modo que ele aponte para a próxima casa à direita, cujo número será maior do que a casa que ele estava apontando. No terceiro cenário, basta decrementar $R$ em uma unidade, para diminuir a soma atual.

Esta solução tem complexidade $O(N)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int N;
    scanf("%d", &N);

    int cs[N];

    for (int i = 0; i < N; ++i)
        scanf("%d", &cs[i]);

    int K;
    scanf("%d", &K);

    int L = 0, R = N - 1;

    while (L <= R)
    {
        int s = cs[L] + cs[R];

        if (s == K)
        {
            printf("%d %d\n", cs[L], cs[R]);
            return 0;
        } else if (s < K)
            ++L;
        else
            --R;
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

auto solve(int N, int K, const vector<int>& cs)
{
    auto L = 0, R = N - 1;

    while (L <= R)
    {
        auto s = cs[L] + cs[R];

        if (s == K)
            return make_pair(cs[L], cs[R]);
        else if (s < K)
            ++L;
        else
            --R;
    }

    return make_pair(-1, -1);
}

int main()
{
    ios::sync_with_stdio(false);

    int N;
    cin >> N;

    vector<int> cs(N);

    for (auto& c : cs)
        cin >> c;

    int K;
    cin >> K;

    auto [a, b] = solve(N, K, cs);

    cout << a << ' ' << b << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```python
N = int(input())
cs = []

for _ in range(N):
    cs.append(int(input()))

K = int(input())

L = 0
R = N - 1

while L <= R:
    s = cs[L] + cs[R];

    if s == K:
        print(f'{cs[L]} {cs[R]}')
        break
    elif s < K:
        L += 1
    else:
        R -= 1
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.util.Arrays;

public class solution {
    public static void main(String[] args) {
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        int N = 0, K = 0;
        int cs[] = null;

        try {
            String line = in.readLine();
            N = Integer.parseInt(line);

            cs = new int[N];

            for (int i = 0; i < N; ++i)
            {
                line = in.readLine();
                cs[i] = Integer.parseInt(line);
            }

            line = in.readLine();
            K = Integer.parseInt(line);
        } catch (Exception ex)
        {
        }
        
        int L = 0, R = N - 1;

        while (L <= R)
        {
            int s = cs[L] + cs[R];

            if (s == K)
            {
                System.out.println(Integer.toString(cs[L]) + " " + Integer.toString(cs[R]));
                break;
            } else if (s < K)
                ++L;
            else
                --R;
        }
    }
}
```
</details>

## Banco

Há duas soluções possíveis para este problema. A primeira delas consiste em manter um vetor $c$, onde
$c(i)$ indica o instante em que o caixa $i$ estará pronto para o próximo atendimento. Inicialmente,
$c(i) = 0$ para todo $i = 1, 2, \ldots, C$.

Agora, para cada cliente $j$ na fila, deve-se procurar o caixa $k$ tal que

$$
c(k) = \min\lbrace c(1), c(2), \ldots, c(C)\rbrace
$$

Este caixa atenderá este cliente no instante $t = \max(c(k), T_j)$. Se $c(k) - T_j > 20$, isto significa
que o cliente esperou 20 minutos ou mais, fato que deve ser contabilizado na resposta. Assim que iniciar o atendimento do cliente $j$, o caixa $k$ só tornará a ficar livre no instante $c(k) = t + T_j$. 

A resposta será o número de clientes que esperaram 20 minutos ou mais antes de serem atendidos. Esta solução tem complexidade $O(NC)$ (veja a solução em C).

Em linguagem que tem, em sua biblioteca padrão, suporte para _heaps_, é possível instanciar uma _min heap_ para armazenar os instantes que os caixas estarão livres. Isto permite identificar qual é o próximo caixa livre em $O(\log C)$, o que leva a uma solução $O(N\log(C))$ (veja a solução em C++).

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int max(int a, int b)
{
    return a > b ? a : b;
}

int main()
{
    int C, N;
    scanf("%d %d", &C, &N);

    int cs[C];

    for (int i = 0; i < C; ++i)
        cs[i] = 0;

    int ans = 0;

    for (int i = 0; i < N; ++i)
    {
        int T, D;
        scanf("%d %d", &T, &D);

        int c = 0, t = cs[c];

        for (int j = 1; j < C; ++j)
            if (cs[j] < cs[c])
            {
                t = cs[j];
                c = j;
            }

        ans += t - T > 20;
        cs[c] = max(t, T) + D;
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
using ii = pair<int, int>;

auto solve(size_t C, vector<ii>& xs)
{
    priority_queue<int, vector<int>, greater<int>> pq;
    auto ans = 0;

    for (auto [T, D] : xs)
    {
        if (pq.size() < C)
        {
            pq.push(T + D);
        } else
        {
            auto t = pq.top();
            pq.pop();

            ans += t - T > 20;
            pq.push(max(t, T) + D);
        }
    }

    return ans;
}

int main()
{
    ios::sync_with_stdio(false);

    int C, N;
    cin >> C >> N;

    vector<ii> xs(N);

    for (auto& [T, D] : xs)
        cin >> T >> D;

    cout << solve(C, xs) << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```python
from heapq import heappop, heappush, heapify

C, N = map(int, input().split())

h = []
heapify(h)

ans = 0

for _ in range(N):
    T, D = map(int, input().split())

    if len(h) < C:
        heappush(h, T + D)
    else:
        t = heappop(h)

        if t - T > 20:
            ans += 1

        heappush(h, max(t, T) + D)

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

        int C = scanner.nextInt();
        int N = scanner.nextInt();

        int[] cs = new int[C];

        for (int i = 0; i < C; ++i) {
            cs[i] = 0;
        }

        int ans = 0;

        for (int i = 0; i < N; ++i) {
            int T = scanner.nextInt();
            int D = scanner.nextInt();

            int c = 0, t = cs[c];

            for (int j = 1; j < C; ++j) {
                if (cs[j] < cs[c]) {
                    t = cs[j];
                    c = j;
                }
            }

            if (t - T > 20) {
                ans += 1;
            }

            cs[c] = Math.max(t, T) + D;
        }

        System.out.println(ans);
    }
}
```
</details>
