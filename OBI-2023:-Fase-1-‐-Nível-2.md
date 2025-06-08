## Colchão

Mantida fixa a orientação da porta, o problema consiste em determinar se alguma das três faces do colchão ($AB, AC$ ou $BC$), rotacionadas ou
não, pode passar pela porta. O predicado `fit()` abaixo retorna verdadeiro se a face $xy$ (ou sua rotação $yx$) passa pela porta $LH$:
```cpp
bool fit(int x, int y, int L, int H)
{
    return (x <= L and y <= H) or (y <= L and x <= H);
}
```

Implementado este predicado, a solução consiste em verificar as três faces do colchão. Esta solução tem complexidade $O(1)$. É possível 
implementar as verificações diretamente no código, sem necessidade de uma função auxiliar, pois são apenas 6 testes.

É possível reduzir o número de testes ordenando as dimensões $A, B, C$ do colchão e as dimensões $H, L$ da porta. Assumindo que $A\leq B\leq C$
e $L\leq H$, basta um único teste: $A \leq L\ \land\ B\leq H$. Esta variante foi implementada na solução em Python apresentada abaixo.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int A, B, C, H, L;
    scanf("%d %d %d %d %d", &A, &B, &C, &H, &L);

    if ((A <= H && B <= L) || (B <= H && A <= L) ||
        (A <= H && C <= L) || (C <= H && A <= L) ||
        (B <= H && C <= L) || (C <= H && B <= L))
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

bool fit(int A, int B, int H, int L)
{
    return (A <= H and B <= L) or (B <= H and A <= L);
}

int main()
{
    int A, B, C, H, L;
    cin >> A >> B >> C >> H >> L;

    auto ans = fit(A, B, H, L) or fit(A, C, H, L) or fit(B, C, H, L); 

    cout << (ans ? 'S' : 'N') << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```Python
A, B, _ = sorted(map(int, input().split()))
H, L = sorted(map(int, input().split()))

if A <= H and B <= L:
    print("S")
else:
    print("N")
```
</details>


<details>
    <summary><b>Solução em Java</b></summary>

```java
import java.util.Scanner;

public class Main {

    public static boolean fit(int A, int B, int H, int L) {
        return (A <= H && B <= L) || (B <= H && A <= L);
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int A = scanner.nextInt();
        int B = scanner.nextInt();
        int C = scanner.nextInt();
        int H = scanner.nextInt();
        int L = scanner.nextInt();

        boolean ans = fit(A, B, H, L) || fit(A, C, H, L) || fit(B, C, H, L); 

        if (ans)
            System.out.println("S");
        else
            System.out.println("N");
    }
}
```
</details>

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

## Vende-se

O problema consiste em determinar a distância máxima entre os prédios remanescentes, após a exclusão de $K$ deles. Há 

$$
C_N^K = \binom{N}{K} = \frac{N!}{K!(N - K)!}
$$

maneiras de se escolher os prédios a serem resolvidos. Uma solução que avalia todas estas possíveis remoções leva a um veredito TLE, exceto
na subtarefa 1, que restringe $N$ a, no máximo, 10, e que vale 30 pontos.

Para resolver o problema no caso geral, considere que, após a remoção de $K$ prédios, restem os prédios $Y_1, Y_2, \ldots, Y_{N - K}$. Suponha
que, dentre ele, o prédio $Y_a$ seja o mais próximo do início da avenida e que $Y_b$ seja o mais distante. Neste cenário, a distância entre
o primeiro e o último, que deve ser minimizada, será dada por $Y_b - Y_a$.

Agora, fixe um prédio $X_j$ qualquer. Vamos construir uma remoção de $K$ elementos de tal forma que $X_j$ seja o mais próximo e que a distância entre ele e o último prédio seja a menor possível. Para que isso seja possível, primeiramente devemos remover todos os elementos $X_i$ da sequência tais que $X_i < X_j$ (o texto do problema garante que todos os prédios estão em posições distintas). Se o número de prédios que atendem a esta condição for maior do que $K$, não é possível tal construção.

Se o total de prédio mais próximos da avenida do que $X_j$ for menor ou igual a $K$, então removemos todos eles. Se ainda for necessário remover algum prédio, devemos excluir primeiramente o que estiver mais distante de $X_j$, em seguida o segundo mais distante, e assim por diante. Procedendo desta maneira, restarão apenas $N - K$ prédios e a distância será $X_k - X_j$, onde $X_k$ é o prédio mais distante que não foi removido.

A solução do problema consiste em avaliar todos os elementos, isto é, fazer $j = 1, 2, \ldots, N$ e registrar a menor distância obtida. Esta construção pode ser feita em $O(1)$ se ordenarmos a sequência $X_1, X_2, \ldots, X_N$ em ordem crescente. Daí, para cada $j$, verificar se a posição $k = j + (N - K - 1)$ ainda é válida, isto é, se $k\leq N$. Se $k$ for válido, a distância será $X_k - X_i$.

O custo da ordenação é $O(N\ \log\ N)$ e cada um das $N$ verificações custa $O(1)$, de modo que a solução tem complexidade $O(N\ \log\ N)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>
#include <stdlib.h>

#define oo 1000000000
#define MAX 100001

int comp(const void* a, const void* b)
{
    return *((int *) a) - *((int *) b);
}

int xs[MAX];

int main()
{
    int N, K;
    scanf("%d %d", &N, &K);

    for (int i = 0; i < N; ++i)
        scanf("%d", xs + i);

    qsort(xs, N, sizeof(int), comp);

    int ans = oo;

    for (int i = 0, j = N - K - 1; j < N; ++i, ++j)
        if (ans > xs[j] - xs[i])
            ans = xs[j] - xs[i];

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

constexpr int oo { 1'000'000'000 };

auto solve(int N, int K, vector<int>& xs)
{
    sort(xs.begin(), xs.end());

    auto ans = oo;

    for (int i = 0, j = N - K - 1; j < N; ++i, ++j)
        ans = min(ans, xs[j] - xs[i]);

    return ans;
}

int main()
{
    ios::sync_with_stdio(false);

    int N, K;
    cin >> N >> K;

    vector<int> xs(N);

    for (auto& x : xs)
        cin >> x;

    cout << solve(N, K, xs) << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```python
N, K = map(int, input().split())
xs = sorted(map(int, input().split()))
ans = 10**9

for j in range(N - K - 1, N):
    i = j - (N - K - 1)
    ans = min(ans, xs[j] - xs[i])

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

         int N = scanner.nextInt();
         int K = scanner.nextInt();

         int xs[] = new int[N];

         for (int i = 0; i < N; ++i)
             xs[i] = scanner.nextInt();


        Arrays.sort(xs);
        int ans = 1000000000;

        for (int j = N - K - 1; j < N; ++j) {
            int i = j - (N - K - 1);
            ans = Math.min(ans, xs[j] - xs[i]);
        }

        System.out.println(ans);
     }
 }
```
</details>

## Catálogo de Músicas

Uma possível solução para este problema contém várias etapas, cada uma associada a um subproblema.

A primeira delas é processar a entrada de modo a construir a árvore de diretórios e arquivos. Os nós desta árvores serão números inteiros não-negativos, com zero indicado a pasta raiz. Nesta etapa serão declaradas e preenchidas quatro estruturas, que armazenam informações para um nó $u$:

1. o vetor `leaf`, onde `leaf[u]` é igual a 1 se $u$ está associado ao nome de uma música; caso contrário (se está associado a um nome de diretório), `leaf[u] = 0`;
2. o vetor `len`, onde `len[u]` é o número de caracteres que compõe o nome do diretório ou nome da música associada ao nó $u$;
3. o vetor `parent`, onde `parent[u]` é o número que indica o nó pai de $u$. Se $u$ é a raiz, então `parent[0] = -1`, indicando que ele não tem pai na árvore; e
4. o vetor `adj`, onde `adj[u]` é um dicionário, onde cada chave é o nome do diretório ou nome da música de um de seus filhos $v$, sendo o $v$ o valor associado a chave.

Estas estruturas podem ser preenchidas iterativamente em um laço que lê cada um nos $N$ arquivos da entrada. Para cada arquivo, é preciso separar os diretórios do nome do arquivo (são separados pelo caractere `/`). Uma vez separados, inicia-se uma travessia no nó raiz ($u = 0$) e se confronta o nome do componente com o dicionário `adj[u]`: se o nome não estiver entre as chaves do dicionário, é preciso tomar as seguintes providências:

1. criar um novo nó $v$, com o menor inteiro positivo ainda não usado para representar um nó;
1. atualizar `leaf[v]`, indicado se $v$ está associado a um nome de diretório ou nome de arquivo;
1. indicar que $u$ é pai de $v$ (`parent[v] = u`);
1. registrar o tamanho do nome associado a $v$ no vetor `len`;
1. iniciar o dicionário `adj[v]`; e
1. atualizar o dicionário `adj[u]`, incluindo o nome como chave e $v$ como valor.

Após estas atualizações basta prosseguir no laço, atualizando `u` com o valor de `adj[u][nome]`. Esta primeira etapa tem complexidade $O(NS\log S)$, onde $S$ é o tamanho do maior caminho de arquivo dado na entrada.

A segunda etapa consiste em uma travessia em profundidade (DFS) na árvore de diretórios e arquivos, com o intuito de obter dois novos vetores:

1. `nodes`, onde `nodes[u]` indica o número de arquivos que podem ser acessados a partir de `u`;
1. `cost`, onde `cost[u]` é o custo da representação de todos os arquivos que estão na subárvore que tem `u` como raiz.

Ambos vetores são preenchidos recursivamente, por meio da travessia. O caso base acontece nas folhas: se `leaf[u] = 1`, então `nodes[u] = 1` e `cost[u] = len[u]`. Para um nó $u$ que não é folha, temos que

$$
    nodes[u] = \sum_{v\in adj[u], v\neq parent[u]} nodes[v],
$$

isto é, o número de nós folhas na subárvore cuja raiz é $u$ é dado pelo número de nós folhas de seus filhos. Já o custo será dado por

$$
    cost[u] = \sum_{v\in adj[u], v\neq parent[u]} cost[v] + \delta_0(leaf[v])\times nodes[v](len[v] + 1),
$$

onde $\delta_0(x) = 1$, se $x = 0$, ou zero, caso contrário. O custo é a soma dos custos de seus filhos e, caso $u$ não seja folha, cada caminho até uma folha deve ser prefixado pelo nome do diretório mais o caractere `/` (na soma cima, o tamanho deste prefixo é dado por $len[v] + 1$). Esta etapa tem complexidade $O(V)$, onde $V$ é o número de vértices  da árvore.

Por fim, a última etapa consiste em avaliar, para cada nó $u$ que não seja folha, qual seria o custo da representação de se usar $u$ como diretório raiz. Faça $v = u$ e seja $p$ o pai de $v$ na árvore (isto é, `p = parent[v]`). Inicialmente, o custo $c$ para $u$ é dado por $c =$ `cost[v]`. Agora, enquanto $v$ não for a raiz (nas convenções adotadas até o momento, se $p\neq -1$), o custo deve ser acrescido do custo do pai, subtraído do custo de $v$, onde deve ser descontado os prefixos dos caminhos que passam por $v$ (que, em `cost[p]`, são iguais a `len[v] + 1`) e acrescidos o prefixo `../` (cujo tamanho inicial é 3). Atualizado o custo, tanto $v$ quando $p$ devem ser atualizados: $v = p, p =$ `parent[v]`. Deve se também atualizar o tamanho do prefixo, acrescentando ao seu valor corrente 3 unidades. 

Como o problema garante que a altura da árvore é, no máximo, igual a 100, esta etapa final tem complexidade $O(V)$, com constante multiplicada por este fator 100.

<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

void nodes_and_cost(int u, int p, vector<int>& nodes, vector<int>& cost, const vector<map<string, int>>& adj, const vector<int>& leaf, const vector<int>& len)
{
    if (leaf[u])
    {
        nodes[u] = 1;
        cost[u] = len[u];
        return;
    }

    nodes[u] = 0;
    cost[u] = 0;

    for (auto [_, v] : adj[u])
    {
        if (v == p)
            continue;

        nodes_and_cost(v, u, nodes, cost, adj, leaf, len);
        nodes[u] += nodes[v];
        cost[u] += cost[v] + (leaf[v] ? 0 : nodes[v]*(len[v] + 1));
    }
}

auto solve(const vector<map<string, int>>& adj, const vector<int>& leaf, const vector<int>& len, const vector<int>& parent)
{
    int M = (int) adj.size();
    vector<int> nodes(M), cost(M);

    nodes_and_cost(0, -1, nodes, cost, adj, leaf, len);

    int ans = cost[0];

    for (int u = 1; u < M; ++u)
    {
        if (leaf[u])
            continue;

        auto total = cost[u], v = u, p = parent[v], prefix = 3;

        while (p != -1)
        {
            auto c = cost[p] - cost[v] - (len[v] + 1)*nodes[v];
            c += (nodes[p] - nodes[v])*prefix;

            total += c;
            prefix += 3;
            v = p;
            p = parent[v];
        }

        ans = min(ans, total);
    }

    return ans;
}

int main()
{
    ios::sync_with_stdio(false);

    int N;
    cin >> N;

    vector<map<string, int>> adj(1);
    vector<int> leaf { 0 }, parent { -1 }, len { 0 };
    int next = 1;

    while (N--)
    {
        string filename;
        cin >> filename;

        istringstream iss(filename);
        string s;

        int u = 0, last = 0;

        while (getline(iss, s, '/'))
        {
            if (adj[u].count(s) == 0)
            {
                leaf.emplace_back(0);
                parent.emplace_back(u);
                len.emplace_back(s.size());
                adj.push_back({ });
                last = next;
                adj[u][s] = next++;
            } 

            u = adj[u][s];
        }

        leaf[last] = 1;
    }

    cout << solve(adj, leaf, len, parent) << '\n';

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em Python</b></summary>

```python
import sys

def nodes_and_cost(u, p, nodes, cost, adj, leaf, size, parent):
    if leaf[u]:
        nodes[u] = 1
        cost[u] = size[u]
        return

    nodes[u] = 0
    cost[u] = 0

    for v in adj[u].values():
        if v == p:
            continue

        nodes_and_cost(v, u, nodes, cost, adj, leaf, size, parent)
        nodes[u] += nodes[v]
        cost[u] += cost[v];

        if not leaf[v]:
            cost[u] += nodes[v]*(size[v] + 1)

def solve(adj, leaf, size, parent):
    M = len(adj)
    cost = [0]*M
    nodes = [0]*M

    nodes_and_cost(0, -1, nodes, cost, adj, leaf, size, parent)

    ans = cost[0]

    for u in range(1, M):
        if leaf[u]:
            continue

        total = cost[u]
        v = u
        p = parent[v]
        prefix = 3;

        while p != -1:
            c = cost[p] - cost[v] - (size[v] + 1)*nodes[v]
            c += (nodes[p] - nodes[v])*prefix

            total += c
            prefix += 3
            v = p
            p = parent[v]

        ans = min(ans, total)

    return ans


if __name__ == '__main__':

    N = int(input())
    nxt = 1

    parent = [-1]
    leaf = [0]
    size = [0]
    adj = [{}]

    for _ in range(N):
        tokens = input().strip().split('/')
        u = 0
        last = 0

        for token in tokens:
            if token not in adj[u]:
                leaf.append(0);
                parent.append(u);
                size.append(len(token))
                adj.append({ });
                adj[u][token] = nxt;
                last = nxt;
                nxt += 1

            u = adj[u][token]

        leaf[last] = 1

    print(solve(adj, leaf, size, parent))
```
</details>
