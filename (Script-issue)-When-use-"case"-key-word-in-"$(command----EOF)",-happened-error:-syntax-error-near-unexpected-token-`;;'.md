# Description
When the code follow this, show the error: syntax error near unexpected token `;;'


`results=$(bash ../Login/login.sh -mn ${mgmtId} << 'EOF'`

    `case ${patchMd5} in`
      `"Conditions 1")`
          `"Command 1"`
      `;;`
      `*)`
          `"Command 2"`
      `;;`
    `esac`
`EOF`
`)`

# Reason
"$ ("in conflict with the case text")".

# Solution
Change "$()" to "``".

## Reference
[Detailed description in Japanese](https://qiita.com/richmikan@github/items/8eebbacc73f80c18a728)