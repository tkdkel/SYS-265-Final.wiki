# DFS01 & 02 Configuration

* Set IP's to 10.0.5.150 (dfs1) & 10.0.5.156 (dfs2)
* Set gateway to 10.0.5.2
* Set DNS to 10.0.5.5

## File sharing configuration

* Created GPO to map the drives
* Configured GPO -> Drive Maps -> Mapped Drive
* Configured Drive location via "\\dfs1-final\XFS-1 " & "\\dfs2-final\ZSS"

![df](https://user-images.githubusercontent.com/71039974/166185558-837b19eb-8b4d-499d-a20a-c27566c8369f.png)

