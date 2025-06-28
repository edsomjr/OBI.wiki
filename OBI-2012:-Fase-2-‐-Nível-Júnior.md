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

