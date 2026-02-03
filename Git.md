Git - бесплатная, open-source система контроля версий (VCS) для кода программ.
Разработана Линусом Торвальдсом в нулевых годах для хранения версий кода ядра Linux (одного из самых больших open-source проектов [с тысячами разработчиков](https://github.com/torvalds/linux/graphs/contributors)) после того, как владелец проприетарной системы контроля версий Ларри МакВой поругался с разработчиками Linux и отозвал лицензию (после чего знаменитый разработчик, адепт ПО с открытым исходным кодом Ричард Столлман написал ироническую заметку [Thank you, Larry McVoy](https://www.gnu.org/philosophy/mcvoy.en.html), имея в виду, что поступок Ларри показал сообществу программистов, насколько более надёжными являются open-source проекты по сравнению с проприетарными).

GitHub - самый популярный (наряду с GitLab, BitBucket и SourceForge) сайт, который предоставляет возможность хранения Git-репозиториев.
На самом деле, для того, чтобы у Вас был репозиторий, сервер не обязателен: можно в любой папке выполнить в терминале команду
```bash
git init
```
и эта папка станет Git-репозиторием.

Несколько лет назад я писал [материал по использованию Git + GitHub](https://github.com/braille-systems/learn-braille/wiki/pull-request).
Там же есть ссылка на видео.

Он немного устарел:
- теперь вместо команды `git checkout <имя ветки>` принято использовать `git switch <имя ветки>`, хотя предыдущая работала
- в видео я клонирую (т.е. скачиваю к себе на компьютер) с GitHub репозиторий, используя протокол HTTPS. Сейчас так всё ещё можно делать, но только для чтения: чтобы выгрузить свои изменения обратно на GitHub, нужна аутентификация через SSH-ключ.
О том, как это настроить, есть неплохая серия статей от GitHub:
   - [Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
   - [Adding a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
   - [Testing your SSH connection](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)

    После этого можно клонировать репозитории, используя SSH, например так:
    ```shell
    git clone git@github.com:zuevval/cpp_project_example.git
    ```
---

Ещё одна полезная ссылка: https://learngitbranching.js.org/?locale=ru_RU
