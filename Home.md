# How to maintains the meet info

## Markdown

You can check [Markdown Syntax](https://daringfireball.net/projects/markdown/syntax) for writing in Markdown.

## Update

You can clone [this project](https://github.com/Waynehfut/meet) to your local machine and sync by git (recommend).

Please init your git info on your computer first, considering references this [post](https://blog.waynehfut.com/2020/02/20/quickgittur/).

```shell
git clone git@github.com:Waynehfut/meet.git
# after making some modification
git commit -m "modify message"
git pull origin
git push origin gh-pages
```

DO NOT push any unrelate file to the git and please double check the push info to avoid any issues.

### Attachments

Please place your attachments in the `attachments`'s corresponding folder, and access the item with the relative path, such as:

```markdown
[attachments](/attachments/other/step-wise-approach-cnn-model-77-0344-accuracy.ipynb)
```

![Attachments](https://raw.githubusercontent.com/Waynehfut/blog/img/img/20201118133216.png)

### Add record

You can manually edit the [index.md](https://github.com/Waynehfut/meet/blob/gh-pages/index.md) on your local git repo with any text editor you like.
Or you can edit the [index.md](https://github.com/Waynehfut/meet/blob/gh-pages/index.md) file manually on this page.
![Check here](https://raw.githubusercontent.com/Waynehfut/blog/img/img/20201118133714.png)

## Check status

You can check the [Meet](http://meet.waynehfut.com/) for most recent update.
