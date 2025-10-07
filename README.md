# pnpm-lockfile-update-research

Compare updating pnpm-lock.yaml:

- v8 to v10
- v8 to v9
- v8 to v9 to v10

```shell
 $ sdiff -s <(git show main:pnpm-lock.yaml | grep integrity) <(git show v8-v10:pnpm-lock.yaml | grep integrity)   
    resolution: {integrity: sha512-CPB+UL9XMT/Av+pJxCKGhdx+yg |     resolution: {integrity: sha512-5P5UgAr0+aBmNiplks08JLw+AW
    resolution: {integrity: sha512-eSRppjcPIatRIMC1U6UngP8XFc |     resolution: {integrity: sha512-N8SpfPUnUp1bK+PMYW8qSWdl9U
    resolution: {integrity: sha512-1fygroTLlHu66zi26VoTDv8yRg |     resolution: {integrity: sha512-xceH2snhtb5M9liqDsmEw56le3
    resolution: {integrity: sha512-CtuThmgHNg7zIZWAXi3AsyIzA3 |     resolution: {integrity: sha512-UOShsPwz7NrMUqhR6t0hWjFduv
    resolution: {integrity: sha512-R0XvVJ9WusLiqTCEiGCmICCMpl |     resolution: {integrity: sha512-UXWMKhLOwVKb728IUtQPXxfYU+
    resolution: {integrity: sha512-336iVw3rtn2BUK7ORdIAHTyxHG |     resolution: {integrity: sha512-oJFu94HQb+KVduSUQL7wnpmqnf

$ sdiff -s <(git show main:pnpm-lock.yaml | grep integrity) <(git show v8-v9:pnpm-lock.yaml | grep integrity) 
# diff なし

$ sdiff -s <(git show main:pnpm-lock.yaml | grep integrity) <(git show v8-v9-v10:pnpm-lock.yaml | grep integrity)
# diff なし
```