# xla2.0

Проект использует XLA как отдельный Git submodule.

## Получение

```powershell
git clone https://github.com/Goosidze/xla2.0.git
cd xla2.0
git submodule update --init --recursive
```

После инициализации структура будет такой:

```text
xla2.0/
├── .git/
├── .gitmodules
├── README_RU.md
└── xla/
    └── отдельный XLA repository
```

## Обновление XLA

```powershell
git -C .\xla pull --ff-only
git add .\xla
git commit -m "Update XLA submodule"
git push
```

Родительский repository хранит ссылку на конкретный commit XLA. Исходники
XLA не merge-ятся с исходниками проекта.
