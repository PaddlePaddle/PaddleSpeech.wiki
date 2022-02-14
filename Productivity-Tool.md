# 生产效率工具

## [Pip Stats](https://pypistats.org/)

* https://pypistats.org/search/paddlespeech

## 代码统计与度量

### Commit Number
```
git log --author='Hui Zhang' --since="2021-01-01" --no-merges | grep -e 'commit [a-zA-Z0-9]*' | wc -l
```

### Code Line Number
```
git log --author="Hui Zhang" --pretty=tformat: --numstat | awk '{ add += $1; subs += $2; loc += $1 - $2 } END { printf "%s ++ %s -- %s total\n", add, subs, loc }' -
```

## Linux 账号管理
```
userdel username
useradd -m -d /mnt/username username
passwd username
``` 
