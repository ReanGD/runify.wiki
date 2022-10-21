- В файле [server/Makefile](https://github.com/ReanGD/runify/blob/master/server/Makefile) меняем "RUNIFY_VERSION" на новый номер версии.
- В файле [ui/pubspec.yaml](https://github.com/ReanGD/runify/blob/master/ui/pubspec.yaml) меняем "version" на новый номер версии.
- В файле [CHANGELOG.md](https://github.com/ReanGD/runify/blob/master/CHANGELOG.md) добавляем описание новой версии в соответствии с правилами описанными на [keepachangelog.com](https://keepachangelog.com/).

Создаем тег в формате:
  - **vX.Y.Z** (н-р **v1.23.456**) - это конечный релиз, обязательно должен начинаться с **v**
  - **vX.Y.Z-draft1** (н-р **v1.23.456-draft1**) - это черновик релиза, обязательно после основной версии должен быть символ "**-**"
  - **vX.Y.Z-rc2** (н-р **v1.23.456-rc2**) - это релиз кандидат, обязательно после основной версии должен быть символ "**-**"

Комитим тег, н-р:
```bash
git tag v1.23.456-rc1
git push origin --tags
```

При создании нового тега, CI автоматически соберёт и выложит новую версию