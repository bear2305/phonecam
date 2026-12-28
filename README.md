# phonecam
using any phone as a web camera using any browser on you phone


`phonecam` can recover from a stuck camera without a reboot. Linux *can* detect most ways of closing a program, so you get both automatic cleanup and a manual command.


```bash
sudo ./phonecam            # start
sudo ./phonecam --clear    # fix a stuck camera
./phonecam --help          # instructions (also -h, -help, --h)
```

| What happens | How it recovers |
|---|---|
| Ctrl+C, closed terminal or normal `kill` | It cleans up immediately. |
| `kill -9` on the script | A small background watcher cleans up a few seconds later. |
| The watcher is killed too | Run `--clear`, or just start the script again, which cleans up first. |
| Power cut or crash | Rebooting resets everything. |
| Nothing is stuck | `--clear` prints "Nothing to undo." |

If a browser or video app is still using the virtual camera, the script can't remove it. It will tell you to close the app and run `--clear` again.

I checked the syntax, the help options, an unknown option and `--clear` with nothing to undo. I **couldn't test it with a real camera or phone**. To check recovery on your laptop, start it, close the terminal, wait a few seconds, and see whether your built-in camera is back.
