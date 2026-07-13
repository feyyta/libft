# Libft

![Language](https://img.shields.io/badge/langage-C-blue) ![Build](https://img.shields.io/badge/build-make-informational)

Bibliothèque C statique (`libft.a`) réimplémentant from scratch les fonctions essentielles de la libc, plus des utilitaires supplémentaires et une API de listes simplement chaînées. 43 fonctions, aucune dépendance. Sert de socle à mes autres projets C.

## Contenu

```mermaid
mindmap
  root((libft.a))
    Tests de caractères
      ft_isalpha / ft_isdigit
      ft_isalnum / ft_isascii
      ft_isprint
      ft_toupper / ft_tolower
    Mémoire
      ft_memset / ft_bzero
      ft_memcpy / ft_memmove
      ft_memchr / ft_memcmp
      ft_calloc
    Chaînes
      ft_strlen / ft_strdup
      ft_strlcpy / ft_strlcat
      ft_strchr / ft_strrchr
      ft_strncmp / ft_strnstr
      ft_substr / ft_strjoin
      ft_strtrim / ft_split
      ft_strmapi / ft_striteri
    Conversion
      ft_atoi / ft_itoa
    Descripteurs de fichiers
      ft_putchar_fd / ft_putstr_fd
      ft_putendl_fd / ft_putnbr_fd
    Listes chaînées
      ft_lstnew / ft_lstadd_front
      ft_lstadd_back / ft_lstsize
      ft_lstlast / ft_lstdelone
      ft_lstclear / ft_lstiter
      ft_lstmap
```

| Groupe | Contenu |
|---|---|
| Réimplémentations libc | même comportement que `man 3`, cas limites compris (`NULL`, chevauchements, overflows) |
| Utilitaires | `ft_split`, `ft_itoa`, `ft_substr`, `ft_strjoin`, `ft_strtrim`, écriture sur fd |
| Listes chaînées (`t_list`) | création, insertion, itération, mapping, nettoyage |

## Compilation

```bash
make          # libft.a
make bonus    # ajoute les fonctions de listes chaînées
make clean / fclean / re
```

## Utilisation

```bash
cc main.c -L. -lft -I. -o mon_programme
```

```c
#include "libft.h"

char **words = ft_split("découpe sur les espaces", ' ');
```
