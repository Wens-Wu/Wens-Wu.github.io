---
title: nohup
date: 2026-10-29 01:12:35
tags:
---

### 输入/输出重定向

大多数 UNIX 系统命令从你的终端接受输入并将所产生的输出发送回到您的终端。一个命令通常从一个叫标准输入的地方读取输入，默认情况下，这恰好是你的终端。同样，一个命令通常将其输出写入到标准输出，默认情况下，这也是你的终端。

重定向命令列表如下：

| 命令            | 说明                                               |
| :-------------- | :------------------------------------------------- |
| command > file  | 将输出重定向到 file。                              |
| command < file  | 将输入重定向到 file。                              |
| command >> file | 将输出以追加的方式重定向到 file。                  |
| n > file        | 将文件描述符为 n 的文件重定向到 file。             |
| n >> file       | 将文件描述符为 n 的文件以追加的方式重定向到 file。 |
| n >& m          | 将输出文件 m 和 n 合并。                           |
| n <& m          | 将输入文件 m 和 n 合并。                           |
| << tag          | 将开始标记 tag 和结束标记 tag 之间的内容作为输入。 |

>需要注意的是文件描述符 0 通常是标准输入（STDIN），1 是标准输出（STDOUT），2 是标准错误输出（STDERR）。





先看这行命令：

```shell
nohup command </dev/null >>task.log 2>&1 &
```

其中：

- `nohup`  ：启动命令时，将 `SIGHUP` 设为忽略。

- `</dev/null`  ：标准输入读取到 EOF，不再等待键盘输入。。
- `>>task.log`  ：标准输出追加到日志。
- `2>&1`  ：标准错误复制标准输出当前的去向。

- `&`  ：后台执行，立即归还命令提示符。

## 2. 直接可用的启动模板

运行 Python 脚本，并保存进程号：

```
nohup python3 -u task.py </dev/null >>task.log 2>&1 &
pid=$!
printf '%s\n' "$pid" >task.pid
```

- `$!`：最近启动的后台任务的 PID，启动后立即保存。
- `-u`：关闭 Python 标准输出、标准错误的缓冲，便于及时查看日志。
- `task.py`、日志和 PID 文件的相对路径，都基于启动时的当前目录。

实际使用时，先进入项目目录，或使用绝对路径。[依据：Python](https://docs.python.org/3/using/cmdline.html#cmdoption-u)

## 3. 重定向的核心规则

```
# 覆盖日志：每次启动清空旧内容
nohup ./task.sh </dev/null >task.log 2>&1 &

# 追加日志：保留旧内容
nohup ./task.sh </dev/null >>task.log 2>&1 &

# 分开保存正常输出和错误
nohup ./task.sh </dev/null >>task.log 2>>task.err &
```

**重定向从左往右执行。** 对普通命令而言：

```
command >task.log 2>&1   # stdout、stderr 都进日志
command 2>&1 >task.log   # stderr 保留 stdout 原来的去向
```

`2>&1` 是复制当时的文件描述符，不是建立一个持续跟随的关系。[依据：Bash](https://www.gnu.org/s/bash/manual/html_node/Redirections.html)

如果 stdout 仍是终端，GNU `nohup` 默认追加到当前目录的 `nohup.out`；无法写入时尝试 `$HOME/nohup.out`。显式指定日志更清楚。[依据：GNU](https://www.gnu.org/s/coreutils/manual/html_node/nohup-invocation.html)

## 4. 查看、停止、确认结果

```
# 查看最近日志并持续跟踪；Ctrl+C 只退出 tail
tail -n 50 -f task.log

# 读取保存的 PID，核对进程身份
pid=$(cat task.pid)
ps -p "$pid" -o pid,ppid,stat,args

# 确认是目标进程后，请求正常终止
kill -TERM "$pid"
```

PID 文件可能过期，PID 也可能被复用；停止前先核对。杀掉一个 PID，也不等于清理它创建的所有子进程。

**后台启动后的** `**$?**` **不能证明任务成功。** 在启动它的同一个 shell 中，可以等待实际结果：

```
wait "$pid"
rc=$?
printf 'exit=%s\n' "$rc"
```

重新登录后，新 shell 通常无法 `wait` 旧 shell 的任务；`jobs` 也只显示当前 shell 管理的作业。[依据：Bash](https://www.gnu.org/s/bash/manual/bash.html)

## 5. 管道必须整体包住

```
# nohup 只作用于 producer
nohup producer | consumer &
```

要保护整个管道，交给一个受 `nohup` 保护的 shell：

```
nohup bash -o pipefail -c 'producer | consumer' \
  </dev/null >>pipeline.log 2>&1 &
```

把 `producer`、`consumer` 换成实际命令。`pipefail` 让前段失败也能反映到管道退出状态；这里 `$!` 对应包装 shell，不能把它当成整组进程的停止开关。[依据：Bash 管道](https://www.gnu.org/s/bash/manual/html_node/Pipelines.html)

## 6. 必须记住的边界

- **有 PID ≠ 启动成功。** 路径错误、权限不足、依赖缺失，都可能让任务立即退出；启动后检查日志。
- **日志不刷新 ≠ 程序卡死。** 先检查程序自身的输出缓冲。
- `**disown**` **不等于补做** `**nohup**`**。** 它改变 shell 对作业的管理或发送 `SIGHUP` 的行为，不会修复仍连着终端的输入输出。[依据：Bash](https://www.gnu.org/s/bash/manual/html_node/Signals.html)
- `**nohup**` **没有保活和重启能力。** 程序崩溃、机器重启、收到其他终止信号，任务仍会结束。某些系统还会在退出登录时清理整个会话中的进程。[依据：systemd](https://www.freedesktop.org/software/systemd/man/latest/logind.conf.html#KillUserProcesses=)

记住这条常用命令即可：

```
nohup command </dev/null >>task.log 2>&1 &
```
