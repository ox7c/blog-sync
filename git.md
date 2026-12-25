
合并某个commit到另一分支
1. **切换到目标分支**：先进入你想把 commit 放进去的那个分支。    
    ```bash
    git checkout <目标分支>
    ```

2. **执行 cherry-pick**：指定要搬运的 commit ID。
    
    ```bash
       git cherry-pick <commit-ID>
    ```