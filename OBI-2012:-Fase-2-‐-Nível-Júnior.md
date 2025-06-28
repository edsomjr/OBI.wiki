## Pizzaria

Segundo o texto do problema, uma pizza grande tem 8 pedaços e uma pizza pequena tem 4 pedaços.
Assim, $G$ pizzas grandes e $P$ pizzas pequenas totalizam $8G + 4P$ pedaços. Excluindo deste total
Larissa e sua mãe, ainda podem ser convidados $8G + 4P - 2$ amigos.

Esta solução em complexidade $O(1)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int G, P;
    scanf("%d %d", &G, &P);

    printf("%d\n", 8*G + 4*P - 2);

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

auto solve(int G, int P)
{
    return 8*G + 4*P - 2;
}

int main()
{
    int G, P;
    cin >> G >> P;

    cout << solve(G, P) << '\n';

    return 0;
}
```
</details>

<details>
    <summary><b>Solução em Python</b></summary>

```Python
G = int(input())
P = int(input())
print(8*G + 4*P - 2)
```
</details>

<details>
    <summary><b>Solução em Java</b></summary>

```Java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int G = scanner.nextInt();
        int P = scanner.nextInt();
        int ans = G * 8 + P * 4 - 2;

        System.out.println(ans);
    }
}
```
</details>

## Café com Leite

A caneca do cliente tem capacidade de $C$ ml. Após Felipe preparar o café, os $C - D$ ml restantes
serão preenchidos com leite. Como o cliente deseja no mínimo $A$ e, no máximo, $B$ ml de leite,
a resposta do problema será `S` se $A\leq C - D\leq B$.

Esta solução em complexidade $O(1)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int A, B, C, D;
    scanf("%d %d %d %d", &A, &B, &C, &D);

    int leite = C - D;

    if (A <= leite && leite <= B)
        printf("S\n");
    else
        printf("N\n");

    return 0;
}
```
</details>


<details>
    <summary><b>Solução em C++</b></summary>

```cpp
#include <bits/stdc++.h>

using namespace std;

auto solve(int A, int B, int C, int D)
{
    auto leite = C - D;

    return A <= leite and leite <= B ? 'S' : 'N';
}

int main()
{
    int A, B, C, D;
    cin >> A >> B >> C >> D;

    cout << solve(A, B, C, D) << '\n';

    return 0;
}
```
</details>

<details>
    <summary><b>Solução em Python</b></summary>

```Python
A = int(input())
B = int(input())
C = int(input())
D = int(input())

leite = C - D

if A <= leite and leite <= B:
    print('S')
else:
    print('N')
```
</details>

<details>
    <summary><b>Solução em Java</b></summary>

```Java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int A = scanner.nextInt();
        int B = scanner.nextInt();
        int C = scanner.nextInt();
        int D = scanner.nextInt();

        int leite = C - D;

        if (A <= leite && leite <= B) {
            System.out.println("S");
        } else {
            System.out.println("N");
        }
    }
}
```
</details>

## Dieta

Garfield pode ingerir, no máximo, $M$ calorias, e fará $N$ refeições. Em cada refeição ele consome
$P$ gramas de proteína, $G$ gramas de gordura e $C$ gramas de carboidratos. Usando a tabela 
calórica dada no texto do problema, após uma refeição Garfield ingere $4(P + C) + 9G$ calorias.

Assim, usando um laço de repetição (`for` ou `while`) para processar as refeições, é possível 
chegar à resposta de duas maneiras:
1. a cada refeição processada, o total $M$ deve ser atualizado, descontando as calorias ingeridas;
2. acumular o total de calorias ingeridas nas refeições, e ao final subtrair de $M$ este total.

Em ambas abordagens, a solução terá complexidade $O(N)$.

<details>
    <summary><b>Solução em C</b></summary>

```c
#include <stdio.h>

int main()
{
    int N, M;
    scanf("%d %d", &N, &M);

    int ans = M;

    while (N--)
    {
        int P, G, C;
        scanf("%d %d %d", &P, &G, &C);

        ans -= 4*(P + C) + 9*G;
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
using iii = tuple<int, int, int>;

auto solve(int M, const vector<iii>& xs)
{
    auto ans = M;

    for (auto [P, G, C]: xs)
        ans -= 4*(P + C) + 9*G;

    return ans;
}

int main()
{
    ios::sync_with_stdio(false);

    int N, M;
    cin >> N >> M;

    vector<iii> xs(N);

    for (auto& [P, G, C] : xs)
        cin >> P >> G >> C;

    cout << solve(M, xs) << '\n';

    return 0;
}
```
</details>

<details>
    <summary><b>Solução em Python</b></summary>

```Python
N, M = map(int, input().split())
ans = M

for _ in range(N):
    P, G, C = map(int, input().split())
    ans -= 4*(P + C) + 9*G

print(ans)
```
</details>

<details>
    <summary><b>Solução em Java</b></summary>

```Java
import java.util.Scanner;

public class solution {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int N = scanner.nextInt();
        int M = scanner.nextInt();

        int ans = M;

        for (int i = 0; i < N; ++i) {
            int P = scanner.nextInt();
            int G = scanner.nextInt();
            int C = scanner.nextInt();

            ans -= 4*(P + C) + 9*G;
        }

        System.out.println(ans);
    }
}
```
</details>
