## List of elements and type of their values

| type | content | value type |
|------|---------|------------|
| T_CMD | A command | t_cmd * |
| T_INFILE | The name of input file `<` | t_infile * |
| T_OUTFILE | The name of output file `>` | t_outfile * |
| T_PIPE | A command piped with the current command `\|` | t_cmd * |
| T_PIPE_AND | A command piped with `&&` | t_cmd * |
| T_PIPE_OR | A command piped with `\|\|` | t_cmd * |