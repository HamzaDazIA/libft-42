# Libft

**A reusable C library built as part of the 42 curriculum.**

Libft reimplements a selection of common C library functions and adds helpers for strings, memory allocation, file-descriptor output, and singly linked lists. It builds into `libft.a` for use in other C projects.

## At a glance

| Area | Examples |
| --- | --- |
| Character checks and case conversion | `ft_isalpha`, `ft_isdigit`, `ft_toupper`, `ft_tolower` |
| Memory operations | `ft_memset`, `ft_memcpy`, `ft_memmove`, `ft_calloc` |
| String operations | `ft_strlen`, `ft_strlcpy`, `ft_strjoin`, `ft_split`, `ft_strtrim` |
| Number conversion | `ft_atoi`, `ft_itoa` |
| Output to a file descriptor | `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd` |
| Bonus linked lists | Node creation, insertion, traversal, deletion, and clearing |

## Build

Use a Linux or macOS environment with `cc`, Make, and `ar`.

```bash
git clone https://github.com/HamzaDazIA/libft-42.git
cd libft-42
make all
```

This creates `libft.a`. To include the implemented bonus list functions, build the core library first:

```bash
make all
make bonus
```

| Command | Result |
| --- | --- |
| `make all` | Build the core static library |
| `make bonus` | Add the implemented linked-list objects |
| `make clean` | Remove object files |
| `make fclean` | Remove objects and `libft.a` |
| `make re` | Rebuild the core library |

## Use in another project

Create `example.c`:

```c
#include "libft.h"

int main(void)
{
    char *message = ft_strjoin("Hello, ", "Libft!");

    if (!message)
        return (1);
    ft_putendl_fd(message, 1);
    free(message);
    return (0);
}
```

Compile and run from the library directory:

```bash
cc -Wall -Wextra -Werror example.c -I. -L. -lft -o example
./example
```

Expected output:

```text
Hello, Libft!
```

Functions that allocate memory, such as `ft_strjoin`, `ft_split`, and `ft_itoa`, return memory the caller must release. For `ft_split`, free each string and then the array.

## Repository layout

- [libft.h](libft.h): function declarations and the `t_list` type.
- [Makefile](Makefile): compilation and archive targets.
- `ft_*.c`: core implementations.
- `ft_lst*_bonus.c`: implemented linked-list helpers.

## Implementation note

`ft_lstmap` is declared in the header, but its implementation is not included in this repository. The bonus build contains the other eight list helpers; code that calls `ft_lstmap` will need an implementation before it can link.

## Learning focus

Pointers, manual memory management, string manipulation, linked lists, and building reusable static libraries in C.
