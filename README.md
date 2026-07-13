# Libft

![Language](https://img.shields.io/badge/language-C-blue) ![Build](https://img.shields.io/badge/build-make-informational)

Static C library (`libft.a`) re-implementing the essential libc functions from scratch, plus extra utilities and a singly-linked list API. 43 functions, no dependencies. Serves as the base layer for my other C projects.

## Contents

```mermaid
mindmap
  root((libft.a))
    Character checks
      ft_isalpha / ft_isdigit
      ft_isalnum / ft_isascii
      ft_isprint
      ft_toupper / ft_tolower
    Memory
      ft_memset / ft_bzero
      ft_memcpy / ft_memmove
      ft_memchr / ft_memcmp
      ft_calloc
    Strings
      ft_strlen / ft_strdup
      ft_strlcpy / ft_strlcat
      ft_strchr / ft_strrchr
      ft_strncmp / ft_strnstr
      ft_substr / ft_strjoin
      ft_strtrim / ft_split
      ft_strmapi / ft_striteri
    Conversion
      ft_atoi / ft_itoa
    File descriptors
      ft_putchar_fd / ft_putstr_fd
      ft_putendl_fd / ft_putnbr_fd
    Linked lists
      ft_lstnew / ft_lstadd_front
      ft_lstadd_back / ft_lstsize
      ft_lstlast / ft_lstdelone
      ft_lstclear / ft_lstiter
      ft_lstmap
```

| Group | Content |
|---|---|
| libc re-implementations | same behaviour as `man 3`, edge cases included (`NULL`, overlaps, overflows) |
| Extra utilities | `ft_split`, `ft_itoa`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, fd output helpers |
| Linked lists (`t_list`) | creation, insertion, iteration, mapping, cleanup |

## Build

```bash
make          # libft.a
make bonus    # adds the linked-list functions
make clean / fclean / re
```

## Usage

```bash
cc main.c -L. -lft -I. -o my_program
```

```c
#include "libft.h"

char **words = ft_split("split on spaces", ' ');
```
