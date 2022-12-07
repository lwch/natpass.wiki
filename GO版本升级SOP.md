1. 修改`builder`分支`.github/workflows/build-builder-image.yml`中的版本号
2. 修改`builder`分支`action.yml`中的版本号
3. 提交`builder`分支并等待对应版本的builder镜像生成: https://hub.docker.com/r/lwch/natpass-builder/tags
4. 修改`dev`分支`.github/workflows/build-builder-image.yml`中的版本号
