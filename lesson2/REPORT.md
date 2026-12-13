

# Занятие 2

## Задание 1

Замеры скорости будем мерить относительно запусков без него

История последних 3 запусков

<p align="center">
  <img src="image/image-1.png" width="100%">
</p>

<p align="center">
  <img src="image/image-2.png" width="50%">
</p>



### Часть А

Добавлю в шаги работы джобы с установкой зависимости два параметра

```YAML
cache: pip
cache-dependency-path: app/requirements-dev.txt
```

Указывая менеджер пакетов для пакетов которого будет кэш и файл, по которому строится ключ кэша - получим ускорение на хите

Проверим скорость кэша в данном случае. Первый запуск с холодным кэшом ожидается обычным, второй запуск с горячим кэшом уже даст прирост ускорения

Какого-то прям прироста нет, но кэш действительно создался  https://github.com/ThatsRightImKiryu/pipeline-lab/actions/caches

<p align="center">
  <img src="image/image-4.png" width="100%">
</p>

Теперь можно сказать более стабильны 9с в замерах

<p align="center">
  <img src="image/image-5.png" width="100%">
</p>

<p align="center">
  <img src="image/image-7.png" width="100%">
</p>

<p align="center">
  <img src="image/image-8.png" width="100%">
</p>

### Часть Б

В рамках задания необходимо разделить джобу билд на 2 шага, чтобы на этапе билда

Получается из джоба build с run ручным запуском через CLI две такие джобы, дополнительно используя cache-from, cache-to через GitHub Actions

```
      - name: Set buildx
        uses: docker/setup-buildx-action@v3

      - name: Build image/image with Buildx
        uses: docker/build-push-action@v6
        with:
          context: app
          load: true
          build-args: APP_VERSION=${{ github.sha }}
          tags: ghcr.io/thatsrightimkiryu/pipeline-lab:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

После прогрева кэша запуск стал вместо 50с+ – 30с+ https://github.com/ThatsRightImKiryu/pipeline-lab/actions/runs/49006027440

<p align="center">
  <img src="image/image-9.png" width="100%">
</p>

Кэш в дополнительных новых шагах использовался так как он позволяет переиспользовать настройки сборки и кэш BuildKit. Повторный запуск ускорился благодаря использованию ранее собранных слоёв образа. Первый запуск был 62с, второй 38с, третий 34с

## Задание 2

В задании необходимо выполнить несколько условий

1. Триггер для пуша в мейн для опредленных настраивается достаточно просто

   ```yaml
   on:
     push:
       tags: [v*]
   ```
2. Так же необходимо добавить новый шаг формирования меты для использования в билде, пуше и триви
   Из особенностей тут нужно определить id для удобства

Насколько знаю автоматически name в id не транслируется. А вариант с envами мне кажется навороченный
Так же указан github.ref на применение правила только при main

```yaml
    - name: Set docker metadata
        id: docker-metadata
        uses: docker/metadata-action@v5
        with:
          image/images: ghcr.io/thatsrightimkiryu/pipeline-lab
          tags: |
            type=sha,priority=300
            type=semver,pattern={{version}}
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
```

Теперь для новой сборки и штатного пуша будет такой хэш, можно поглядеть в приложении

<p align="center">
  <img src="image/image-10.png" width="50%">
</p>

Выполним пуш релиза(тегированного коммита с sem ver)

<p align="center">
  <img src="image/image-12.png" width="50%">
</p>

<p align="center">
  <img src="image/image-11.png" width="50%">
</p>

Образ собрался в релизах репозитория. Я чуток игрался с тегом 0.1.0, думаю некритично, если будет 0.1.1 вместо этого. В любом случае релиз собрался

![alt text](image/image-56.png)

Для проверки sem ver образа необходимо подменить docker-compose
```yaml
 services:
   app:
    image/image: localhost:8081/docker/thatsrightimkiryu/pipeline-lab:0.1.1
```

Тогда получим "релизную версию" приложения локально

<p align="center">
  <img src="image/image-14.png" width="50%">
</p>

## Задание 3

При добавлении доп severity HIGH для Trivy получился внушительный список

<details>
<summary>HIGH ошибки в Trivy</summary>

   ```bash
        Total: 47 (HIGH: 47, CRITICAL: 0)

    ┌───────────────┬─────────────────┬──────────┬──────────────┬───────────────────────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
    │    Library    │  Vulnerability  │ Severity │    Status    │         Installed Version         │ Fixed Version │                            Title                             │
    ├───────────────┼─────────────────┼──────────┼──────────────┼───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ bsdutils      │ CVE-2026-76642  │ HIGH     │ affected     │ 1:2.41.5-0+deb13u1                │               │ util-linux: util-linux: failed external mount helper still   │
    │               │                 │          │              │                                   │               │ runs privileged X-mount post-hooks                           │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-76642                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78408  │          │              │                                   │               │ util-linux: util-linux: nsenter --join-cgroup leaks root     │
    │               │                 │          │              │                                   │               │ cgroup migration authority                                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78408                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78409  │          │              │                                   │               │ util-linux: util-linux: X-mount.subdir detached-tree         │
    │               │                 │          │              │                                   │               │ resolution can escape via intermediate symlinks              │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78409                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78410  │          │              │                                   │               │ util-linux: util-linux: restricted bind mounts do not pin    │
    │               │                 │          │              │                                   │               │ the source, allowing X-mount.owner/group/mode...             │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78410                   │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ libacl1       │ CVE-2026-54369  │          │              │ 2.3.2-2+b1                        │               │ acl: Symlink traversal privilege escalation via libacl       │
    │               │                 │          │              │                                   │               │ functions                                                    │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-54369                   │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ libblkid1     │ CVE-2026-76642  │          │              │ 2.41.5-0+deb13u1                  │               │ util-linux: util-linux: failed external mount helper still   │
    │               │                 │          │              │                                   │               │ runs privileged X-mount post-hooks                           │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-76642                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78408  │          │              │                                   │               │ util-linux: util-linux: nsenter --join-cgroup leaks root     │
    │               │                 │          │              │                                   │               │ cgroup migration authority                                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78408                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78409  │          │              │                                   │               │ util-linux: util-linux: X-mount.subdir detached-tree         │
    │               │                 │          │              │                                   │               │ resolution can escape via intermediate symlinks              │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78409                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78410  │          │              │                                   │               │ util-linux: util-linux: restricted bind mounts do not pin    │
    │               │                 │          │              │                                   │               │ the source, allowing X-mount.owner/group/mode...             │
    
    📣 Notices:
      - Version 0.77.0 of Trivy is now available, current version is 0.70.0
    
    To suppress version checks, run Trivy scans with the --skip-version-check flag
    
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78410                   │
    ├───────────────┼─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │ liblastlog2-2 │ CVE-2026-76642  │          │              │                                   │               │ util-linux: util-linux: failed external mount helper still   │
    │               │                 │          │              │                                   │               │ runs privileged X-mount post-hooks                           │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-76642                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78408  │          │              │                                   │               │ util-linux: util-linux: nsenter --join-cgroup leaks root     │
    │               │                 │          │              │                                   │               │ cgroup migration authority                                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78408                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78409  │          │              │                                   │               │ util-linux: util-linux: X-mount.subdir detached-tree         │
    │               │                 │          │              │                                   │               │ resolution can escape via intermediate symlinks              │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78409                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78410  │          │              │                                   │               │ util-linux: util-linux: restricted bind mounts do not pin    │
    │               │                 │          │              │                                   │               │ the source, allowing X-mount.owner/group/mode...             │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78410                   │
    ├───────────────┼─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │ libmount1     │ CVE-2026-76642  │          │              │                                   │               │ util-linux: util-linux: failed external mount helper still   │
    │               │                 │          │              │                                   │               │ runs privileged X-mount post-hooks                           │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-76642                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78408  │          │              │                                   │               │ util-linux: util-linux: nsenter --join-cgroup leaks root     │
    │               │                 │          │              │                                   │               │ cgroup migration authority                                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78408                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78409  │          │              │                                   │               │ util-linux: util-linux: X-mount.subdir detached-tree         │
    │               │                 │          │              │                                   │               │ resolution can escape via intermediate symlinks              │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78409                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78410  │          │              │                                   │               │ util-linux: util-linux: restricted bind mounts do not pin    │
    │               │                 │          │              │                                   │               │ the source, allowing X-mount.owner/group/mode...             │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78410                   │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ libncursesw6  │ CVE-2025-69720  │          │              │ 6.5+20250216-2                    │               │ ncurses: ncurses: Buffer overflow vulnerability may lead to  │
    │               │                 │          │              │                                   │               │ arbitrary code execution.                                    │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2025-69720                   │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ libsmartcols1 │ CVE-2026-76642  │          │              │ 2.41.5-0+deb13u1                  │               │ util-linux: util-linux: failed external mount helper still   │
    │               │                 │          │              │                                   │               │ runs privileged X-mount post-hooks                           │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-76642                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78408  │          │              │                                   │               │ util-linux: util-linux: nsenter --join-cgroup leaks root     │
    │               │                 │          │              │                                   │               │ cgroup migration authority                                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78408                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78409  │          │              │                                   │               │ util-linux: util-linux: X-mount.subdir detached-tree         │
    │               │                 │          │              │                                   │               │ resolution can escape via intermediate symlinks              │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78409                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78410  │          │              │                                   │               │ util-linux: util-linux: restricted bind mounts do not pin    │
    │               │                 │          │              │                                   │               │ the source, allowing X-mount.owner/group/mode...             │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78410                   │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ libsqlite3-0  │ CVE-2026-119373 │          │              │ 3.46.1-7+deb13u2                  │               │ sqlite: sqlite: Denial of service via heap-based buffer      │
    │               │                 │          │              │                                   │               │ overflow in FTS5                                             │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-119373                  │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-119374 │          │              │                                   │               │ sqlite: sqlite: Arbitrary code execution via corrupted FTS5  │
    │               │                 │          │              │                                   │               │ index                                                        │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-119374                  │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-119379 │          │              │                                   │               │ sqlite: sqlite: Arbitrary code execution via crafted session │
    │               │                 │          │              │                                   │               │ changesets                                                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-119379                  │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ libsystemd0   │ CVE-2026-16742  │          │              │ 257.13-1~deb13u1                  │               │ systemd: systemd-homed: Local privilege escalation via       │
    │               │                 │          │              │                                   │               │ missing home-record signature verification                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-16742                   │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ libtinfo6     │ CVE-2025-69720  │          │              │ 6.5+20250216-2                    │               │ ncurses: ncurses: Buffer overflow vulnerability may lead to  │
    │               │                 │          │              │                                   │               │ arbitrary code execution.                                    │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2025-69720                   │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ libudev1      │ CVE-2026-16742  │          │              │ 257.13-1~deb13u1                  │               │ systemd: systemd-homed: Local privilege escalation via       │
    │               │                 │          │              │                                   │               │ missing home-record signature verification                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-16742                   │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ libuuid1      │ CVE-2026-76642  │          │              │ 2.41.5-0+deb13u1                  │               │ util-linux: util-linux: failed external mount helper still   │
    │               │                 │          │              │                                   │               │ runs privileged X-mount post-hooks                           │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-76642                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78408  │          │              │                                   │               │ util-linux: util-linux: nsenter --join-cgroup leaks root     │
    │               │                 │          │              │                                   │               │ cgroup migration authority                                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78408                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78409  │          │              │                                   │               │ util-linux: util-linux: X-mount.subdir detached-tree         │
    │               │                 │          │              │                                   │               │ resolution can escape via intermediate symlinks              │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78409                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78410  │          │              │                                   │               │ util-linux: util-linux: restricted bind mounts do not pin    │
    │               │                 │          │              │                                   │               │ the source, allowing X-mount.owner/group/mode...             │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78410                   │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ login         │ CVE-2026-76642  │          │              │ 1:4.16.0-2+really2.41.5-0+deb13u1 │               │ util-linux: util-linux: failed external mount helper still   │
    │               │                 │          │              │                                   │               │ runs privileged X-mount post-hooks                           │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-76642                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78408  │          │              │                                   │               │ util-linux: util-linux: nsenter --join-cgroup leaks root     │
    │               │                 │          │              │                                   │               │ cgroup migration authority                                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78408                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78409  │          │              │                                   │               │ util-linux: util-linux: X-mount.subdir detached-tree         │
    │               │                 │          │              │                                   │               │ resolution can escape via intermediate symlinks              │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78409                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78410  │          │              │                                   │               │ util-linux: util-linux: restricted bind mounts do not pin    │
    │               │                 │          │              │                                   │               │ the source, allowing X-mount.owner/group/mode...             │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78410                   │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ mount         │ CVE-2026-76642  │          │              │ 2.41.5-0+deb13u1                  │               │ util-linux: util-linux: failed external mount helper still   │
    │               │                 │          │              │                                   │               │ runs privileged X-mount post-hooks                           │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-76642                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78408  │          │              │                                   │               │ util-linux: util-linux: nsenter --join-cgroup leaks root     │
    │               │                 │          │              │                                   │               │ cgroup migration authority                                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78408                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78409  │          │              │                                   │               │ util-linux: util-linux: X-mount.subdir detached-tree         │
    │               │                 │          │              │                                   │               │ resolution can escape via intermediate symlinks              │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78409                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78410  │          │              │                                   │               │ util-linux: util-linux: restricted bind mounts do not pin    │
    │               │                 │          │              │                                   │               │ the source, allowing X-mount.owner/group/mode...             │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78410                   │
    ├───────────────┼─────────────────┤          │              ├───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ ncurses-base  │ CVE-2025-69720  │          │              │ 6.5+20250216-2                    │               │ ncurses: ncurses: Buffer overflow vulnerability may lead to  │
    │               │                 │          │              │                                   │               │ arbitrary code execution.                                    │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2025-69720                   │
    ├───────────────┤                 │          │              │                                   ├───────────────┤                                                              │
    │ ncurses-bin   │                 │          │              │                                   │               │                                                              │
    │               │                 │          │              │                                   │               │                                                              │
    │               │                 │          │              │                                   │               │                                                              │
    ├───────────────┼─────────────────┤          ├──────────────┼───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ perl-base     │ CVE-2026-9538   │          │ fix_deferred │ 5.40.1-6+deb13u1                  │               │ perl-Archive-Tar: perl-Archive-Tar: Denial of Service via    │
    │               │                 │          │              │                                   │               │ crafted tar header with large entry...                       │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-9538                    │
    ├───────────────┼─────────────────┤          ├──────────────┼───────────────────────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
    │ util-linux    │ CVE-2026-76642  │          │ affected     │ 2.41.5-0+deb13u1                  │               │ util-linux: util-linux: failed external mount helper still   │
    │               │                 │          │              │                                   │               │ runs privileged X-mount post-hooks                           │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-76642                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78408  │          │              │                                   │               │ util-linux: util-linux: nsenter --join-cgroup leaks root     │
    │               │                 │          │              │                                   │               │ cgroup migration authority                                   │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78408                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78409  │          │              │                                   │               │ util-linux: util-linux: X-mount.subdir detached-tree         │
    │               │                 │          │              │                                   │               │ resolution can escape via intermediate symlinks              │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78409                   │
    │               ├─────────────────┤          │              │                                   ├───────────────┼──────────────────────────────────────────────────────────────┤
    │               │ CVE-2026-78410  │          │              │                                   │               │ util-linux: util-linux: restricted bind mounts do not pin    │
    │               │                 │          │              │                                   │               │ the source, allowing X-mount.owner/group/mode...             │
    │               │                 │          │              │                                   │               │ https://avd.aquasec.com/nvd/cve-2026-78410                   │
    └───────────────┴─────────────────┴──────────┴──────────────┴───────────────────────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
    
    Python (python-pkg)
    ===================
    Total: 1 (HIGH: 1, CRITICAL: 0)
    
    ┌────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬────────────────────────────────────────────────────────┐
    │  Library   │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                         Title                          │
    ├────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼────────────────────────────────────────────────────────┤
    │ setuptools │ CVE-2025-47273 │ HIGH     │ fixed  │ 70.3.0            │ 78.1.1        │ setuptools: Path Traversal Vulnerability in setuptools │
    │            │                │          │        │                   │               │ PackageIndex                                           │
    │            │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2025-47273             │
    └────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴────────────────────────────────────────────────────────┘
   ```

</details>

По репорту можно увидеть, что Fixed Version поле пустое. Значит, что текущие уязвимости в Debian не покрываются новыми версиями, то есть исправление невозможно
Поэтому в Trivy есть флаг ignore-unfixed: true, который пропускает такие недочеты

И еще есть в текущем докерфайле пакет, который можно обновить

`RUN python -m pip install --no-cache-dir --upgrade "setuptools>=78.1.1"`

А так же есть уязвимости библиотек, которые можно так же обновить через докерфайл. `.trivyignore` не делаем, так как исправить уязвимости мы можем, игнорировать будет неправильно

`RUN apt-get update && apt-get install -y --only-upgrade libc-bin libc6 libssl3t64 openssl openssl-provider-legacy libzstd1`

Эти обновления покрывают несколько CVE
- CVE-2026-136270 — glibc, исправление в 2.41-12+deb13u6.
- CVE-2026-107494, CVE-2026-124709 — OpenSSL, исправление в 3.5.10-1~deb13u1.
- CVE-2026-124851 — libzstd1, исправление в 1.5.7+dfsg-1+deb13u1.

После всех исправлений - пайплайн зеленый

<p align="center">
  <img src="image/image-15.png" width="50%">
</p>

Еще заметил, что trivy проверки образа и сам образ запускал на разных версиях питона, поправил это перед исправлениями trivy

## Задание 4

Подложим ломаный ci файл в workflow

<p align="center">
  <img src="image/image-16.png" width="50%">
</p>

Попытался найти глазами несколько ошибок, только одну определил правильно. Нравится играть в угадайку
`run: ruff check app - с неправильным отступом`

Подумал, что проблема в 
- image/image: ghcr.io/${{ github.repository_owner }}/DEMO-APP. DEMO-APP - имя репы и имя образа отличаются, почему-то подумал, что должны совпадать. Но нет
-  $image/image: - смутило, что можно использовать переменные окружения напрямую без mustache. Ошибся

Что на самом деле не так - проверяю наживую, как задании. Не получилось угадать...(

1) Для ошибки в отступе ruff шага для linter странно отображается(кажется дело в целом в парсинге yaml, локально у меня ругается на строку 25), но дело в run  
    ```yaml
    -        - run: ruff check app
    +       - run: ruff check app
    ```

    <p align="center">
      <img src="image/image-17.png" width="50%">
    </p>

2) Вторая ошибка была ошибкой `ERROR: failed to build: invalid tag "ghcr.io/ThatsRightImKiryu/DEMO-APP:81e75738c29d285de8790461aaef2dfef19226fc": repository name must be lowercase`

    Тут мой ник с большими буквами и DEMO-APP тоже. Функции toLower в GH на нашел, впишу as is
    ```yaml
    - image/image: ghcr.io/${{ github.repository_owner }}/DEMO-AP
    + image/image: ghcr.io/thatsrightimkiryu/demo-app
    ```

3) Новая ошибка `failed to fetch anonymous token: unexpected status from GET request to https://ghcr.io/token?scope=repository%3Athatsrightimkiryu%2Fdemo-app%3Apull%2Cpush&service=ghcr.io: 403 Forbidden`

Забылся шаг авторизации в registry
```yaml
    - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
```

После трех(как и обещалось) исправлений пайплайн зеленый

<p align="center">
      <img src="image/image-18.png" width="50%">
    </p>

## Задание 5

Для джобы smoke понадобится шаги: логина в регистри, пул и запуск приложения прямо в ci, проверки здоровья и образа

Схематично получится так
```yaml
smoke:
  needs: docker
  runs-on: ubuntu-24.04-arm
  steps:
    - name: Login to GHCR
      uses: docker/login-action@v3
    - name: Pull and run image
      run: |
        docker pull ...
        docker run ...
    - name: Check health
      run: |
        curl ...
    - name: Check version
      run: |
        curl ...
```

Дополнительно между джобами нужно настроить outputs, для проверки нужных версий
И первый прогон для smoke теста показал `curl: (56) Recv failure: Connection reset by peer`, насколько выяснил из-за того, что не успел запуститься контейнер. В задании описано использовать ретраи, для curl это флаги
`--retry 5 --retry-delay 2 --retry-all-errors`

Выбрал первый вариант, так как он проще, не часто пользуюсь параметрами для curl, их надо вспоминать


<p align="center">
      <img src="image/image-19.png" width="50%">
    </p>

Статус ок

<p align="center">
      <img src="image/image-21.png" width="50%">
    </p>



Чтобы нарочно сломать тест временно поменяем в В app/app.py временно меняем в app.py
```python
def health():
-    return jsonify(status="ok")
+    return jsonify(status="ok"), 500
```

Проверим smoke-test, главное в CI не забыть поставить флаг -f для curl при статус кода 4xx и 5xx

<p align="center">
      <img src="image/image-20.png" width="50%">
    </p>

<details>
<summary>Полный воркфлоу получается такой</summary>

   ```yaml
    smoke:
    needs: docker
    runs-on: ubuntu-24.04-arm

        permissions:
          packages: read
    
        env:
          IMAGE: ghcr.io/thatsrightimkiryu/pipeline-lab
          VERSION: ${{ needs.docker.outputs.version }}
    
        steps:
          - name: Login to GHCR
            uses: docker/login-action@v3
            with:
              registry: ghcr.io
              username: ${{ github.actor }}
              password: ${{ secrets.GITHUB_TOKEN }}
    
          - name: Pull and run image
            run: |
              docker pull "$IMAGE:sha-${GITHUB_SHA::7}"
              docker run -d -p 8000:8000 "$IMAGE:sha-${GITHUB_SHA::7}"
    
          - name: Check health
            run: |
              sleep 5
              curl -f http://localhost:8000/health
    
          - name: Check version
            run: |
              curl -s http://localhost:8000/ | jq -e '.version == env.VERSION'
   ```

</details>

## Задание 6

Создал два локальных репозитория 

<p align="center">
      <img src="image/image-22.png" width="100%">
    </p>

Спуллим последний образ, протегируем его в staging и запушим

![alt text](image/image-27.png)


Promotion нужно выполнять для того, чтобы перед использованием в production можно было протестировать образ. То есть получается своебразный пул образов для тестирования и для прода, чем удобнее управлять, чем в одной свалке

Promotion в jfrog не выглядит сложно

<p align="center">
      <img src="image/image-25.png" width="100%">
    </p>

Нам необходимо промоутить образ, используя copy, так как при дефолтном перемещении образ в стейджинге затрется, чего не всегда хочется. Например для историчности хочется сохранить все образы в стейджинге

![alt text](image/image-30.png)

По команде можно увидеть, что хэш спулленного образа совпадает с хэшом в release локальном репозитории

![alt text](image/image-31.png)

<details>
<summary>Полный вывод `jf rt s "docker-release-local/*"` и скрин репозитория в artifactory</summary>

```
    jf rt s "docker-release-local/*"
    16:41:03 [🔵Info] Searching artifacts...
    16:41:03 [🔵Info] Found 16 artifacts.
    [
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/sha256__07b935dce38fb1ffcd3486423810454749133b4aadf1f94b8eaa31047ecf440c",
        "type": "file",
        "size": 27230001,
        "created": "2026-12-13T12:32:41.446Z",
        "modified": "2026-12-13T10:49:09.000Z",
        "sha1": "0a933426c6f9cf7d4a5ace43ea4a557f880bc56a",
        "sha256": "07b935dce38fb1ffcd3486423810454749133b4aadf1f94b8eaa31047ecf440c",
        "md5": "9d76662c6d77d9f600ab6efebce0e2a9",
        "props": {
          "sha256": [
            "07b935dce38fb1ffcd3486423810454749133b4aadf1f94b8eaa31047ecf440c"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/sha256__48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6",
        "type": "file",
        "size": 30198034,
        "created": "2026-12-13T13:38:32.269Z",
        "modified": "2026-11-24T05:30:43.000Z",
        "sha1": "3b88587b38903bcb3e8f0651b6732503e487dacd",
        "sha256": "48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6",
        "md5": "dcabd2850e39a66443222691b3e3d94a",
        "props": {
          "sha256": [
            "48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/sha256__844d91ae5c3c1137cd3b56bf7da7c803942d91eec3e5b4e4cc3f146a3565c083",
        "type": "file",
        "size": 1612962,
        "created": "2026-12-13T12:32:41.432Z",
        "modified": "2026-12-13T10:49:08.000Z",
        "sha1": "e4af5378d315bfc9866af87ca059796a7c9c65fd",
        "sha256": "844d91ae5c3c1137cd3b56bf7da7c803942d91eec3e5b4e4cc3f146a3565c083",
        "md5": "d16c14b3f63d94e0a3bf58fc7277b2f8",
        "props": {
          "sha256": [
            "844d91ae5c3c1137cd3b56bf7da7c803942d91eec3e5b4e4cc3f146a3565c083"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/sha256__985559e6c7e9d95d1705c4a55b8ee87aea285dd4bd8747d3dc1a0bc1bf0ba016",
        "type": "file",
        "size": 5326605,
        "created": "2026-12-13T12:32:41.457Z",
        "modified": "2026-12-13T10:49:11.000Z",
        "sha1": "b9d4d7ae28b6968be50da5d2641583d3e24bd235",
        "sha256": "985559e6c7e9d95d1705c4a55b8ee87aea285dd4bd8747d3dc1a0bc1bf0ba016",
        "md5": "a57c542aa7bfc100399fe0be5eb4536f",
        "props": {
          "sha256": [
            "985559e6c7e9d95d1705c4a55b8ee87aea285dd4bd8747d3dc1a0bc1bf0ba016"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/sha256__c3d4ec22c88d56a0e3df37be3e290de704ac5068093e6aaac2ca87480e19a528",
        "type": "file",
        "size": 7861,
        "created": "2026-12-13T12:34:44.590Z",
        "modified": "2026-12-13T12:34:16.000Z",
        "sha1": "2ccc7ef958f3cddd46aee8ed1c9805a6dbd44063",
        "sha256": "c3d4ec22c88d56a0e3df37be3e290de704ac5068093e6aaac2ca87480e19a528",
        "md5": "4bfad0669a60a230f5a0ea31af022c9e",
        "props": {
          "sha256": [
            "c3d4ec22c88d56a0e3df37be3e290de704ac5068093e6aaac2ca87480e19a528"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/sha256__12e7edd1a5351e691ce384bb906633774b533d40c679919a0f71bd41bcf22bdb",
        "type": "file",
        "size": 1140,
        "created": "2026-12-13T12:34:45.979Z",
        "modified": "2026-12-13T12:34:16.000Z",
        "sha1": "32f09949688892ab81e49471073dcfcf4f64393b",
        "sha256": "12e7edd1a5351e691ce384bb906633774b533d40c679919a0f71bd41bcf22bdb",
        "md5": "e9d9f70550742960487a4c01bf00d651",
        "props": {
          "sha256": [
            "12e7edd1a5351e691ce384bb906633774b533d40c679919a0f71bd41bcf22bdb"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/manifest.json",
        "type": "file",
        "size": 2196,
        "created": "2026-12-13T13:38:51.416Z",
        "modified": "2026-12-13T13:38:51.416Z",
        "sha1": "8dfa4b9bc025c87205c0aae602c1889c140fe5bb",
        "sha256": "dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057",
        "md5": "7b7a3f30906000d7e5456e6aa3e03284",
        "props": {
          "artifactory.content-type": [
            "application/vnd.oci.image.manifest.v1+json"
          ],
          "docker.architecture": [
            "arm64"
          ],
          "docker.config.media.type": [
            "application/vnd.oci.image.config.v1+json"
          ],
          "docker.manifest": [
            "sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057"
          ],
          "docker.manifest.digest": [
            "sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057"
          ],
          "docker.manifest.type": [
            "application/vnd.oci.image.manifest.v1+json"
          ],
          "docker.os": [
            "linux"
          ],
          "docker.repoName": [
            "pipeline-lab"
          ],
          "oci.artifact.type": [
            "application/vnd.oci.image.config.v1+json"
          ],
          "sha256": [
            "dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/sha256__226fb6b313b12ce882faf519cb42d6e89f8063b552103e61753eb9573b63fd13",
        "type": "file",
        "size": 248,
        "created": "2026-12-13T12:32:41.412Z",
        "modified": "2026-11-24T08:08:22.000Z",
        "sha1": "0db3847b3923c11841fca1e07964fe45124ec52d",
        "sha256": "226fb6b313b12ce882faf519cb42d6e89f8063b552103e61753eb9573b63fd13",
        "md5": "f76e71e4c56ebbb4b8b3e7d66153ca4c",
        "props": {
          "sha256": [
            "226fb6b313b12ce882faf519cb42d6e89f8063b552103e61753eb9573b63fd13"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/sha256__cb82b968e30a0eaf3f0c3a4e1a996dacd981119f68d33d1febff34c1122fb106",
        "type": "file",
        "size": 12058926,
        "created": "2026-12-13T12:32:41.396Z",
        "modified": "2026-11-24T08:08:24.000Z",
        "sha1": "2d7bf72479d4a8b015f9d454471c7c210cd9839e",
        "sha256": "cb82b968e30a0eaf3f0c3a4e1a996dacd981119f68d33d1febff34c1122fb106",
        "md5": "cb5c27f7b4bc3eb8c0c3797f972ea3e3",
        "props": {
          "sha256": [
            "cb82b968e30a0eaf3f0c3a4e1a996dacd981119f68d33d1febff34c1122fb106"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/sha256__688441a9871bac448d8ed3d810bb56b37685da9cf16e4e70f42f635b3861fa6f",
        "type": "file",
        "size": 160,
        "created": "2026-12-13T12:32:41.518Z",
        "modified": "2026-12-13T10:49:06.000Z",
        "sha1": "c613657ace7010f6af1d8ac9030954226576b54d",
        "sha256": "688441a9871bac448d8ed3d810bb56b37685da9cf16e4e70f42f635b3861fa6f",
        "md5": "94d12d9862c6c53f9a2db1229540b6e2",
        "props": {
          "sha256": [
            "688441a9871bac448d8ed3d810bb56b37685da9cf16e4e70f42f635b3861fa6f"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/sha256__578dd12eefd35e9a50d5c450e8b9d2ea116307639f19bff199322e8a3828bb83",
        "type": "file",
        "size": 93,
        "created": "2026-12-13T12:32:41.510Z",
        "modified": "2026-12-13T10:37:50.000Z",
        "sha1": "f34405984c8cb364719e00bfbc32f719347515a3",
        "sha256": "578dd12eefd35e9a50d5c450e8b9d2ea116307639f19bff199322e8a3828bb83",
        "md5": "9e74fba732d265df56aef23bd6cf5cc5",
        "props": {
          "sha256": [
            "578dd12eefd35e9a50d5c450e8b9d2ea116307639f19bff199322e8a3828bb83"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057/sha256__b37b16754da2430b6225ca41d206fdf4b06d72f378fa321a86dc20ee5823f6d8",
        "type": "file",
        "size": 1269932,
        "created": "2026-12-13T12:32:41.492Z",
        "modified": "2026-11-24T08:08:23.000Z",
        "sha1": "be7faa4c730fb51c8caaf63c9d7a568049a66b7c",
        "sha256": "b37b16754da2430b6225ca41d206fdf4b06d72f378fa321a86dc20ee5823f6d8",
        "md5": "82d77b727dafe41a4de1ad7189eb5d82",
        "props": {
          "sha256": [
            "b37b16754da2430b6225ca41d206fdf4b06d72f378fa321a86dc20ee5823f6d8"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:6774e947917bf5893e46ec74b558d39fece7bc58fe4a4422ff4414294bcfd319/sha256__44136fa355b3678a1146ad16f7e8649e94fb4fc21fe77e8310c060f61caaff8a",
        "type": "file",
        "size": 2,
        "created": "2026-12-13T12:42:23.011Z",
        "modified": "2026-12-13T12:42:23.011Z",
        "sha1": "bf21a9e8fbc5a3846fb05b4fa0859e0917b2202f",
        "sha256": "44136fa355b3678a1146ad16f7e8649e94fb4fc21fe77e8310c060f61caaff8a",
        "md5": "99914b932bd37a50b983c5e7c90ae93b",
        "props": {
          "sha256": [
            "44136fa355b3678a1146ad16f7e8649e94fb4fc21fe77e8310c060f61caaff8a"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:6774e947917bf5893e46ec74b558d39fece7bc58fe4a4422ff4414294bcfd319/sha256__f81d583791d28701fbeee8086026ec60db5b65b9c1506b598127054694b13efc",
        "type": "file",
        "size": 24285,
        "created": "2026-12-13T12:34:45.792Z",
        "modified": "2026-12-13T12:34:16.000Z",
        "sha1": "713cf607d25b03b62a460f7968cf53132385cefc",
        "sha256": "f81d583791d28701fbeee8086026ec60db5b65b9c1506b598127054694b13efc",
        "md5": "76246c48b8ff89b79957e7ac925fb25a",
        "props": {
          "sha256": [
            "f81d583791d28701fbeee8086026ec60db5b65b9c1506b598127054694b13efc"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/sha256:6774e947917bf5893e46ec74b558d39fece7bc58fe4a4422ff4414294bcfd319/manifest.json",
        "type": "file",
        "size": 838,
        "created": "2026-12-13T13:38:51.349Z",
        "modified": "2026-12-13T13:38:51.349Z",
        "sha1": "57fb23418d0cc54c1adcadcda08fab11dce03260",
        "sha256": "6774e947917bf5893e46ec74b558d39fece7bc58fe4a4422ff4414294bcfd319",
        "md5": "f8b5efa93f8549749a097ffeba5cd63c",
        "props": {
          "artifactory.content-type": [
            "application/vnd.oci.image.manifest.v1+json"
          ],
          "docker.config.media.type": [
            "application/vnd.oci.empty.v1+json"
          ],
          "docker.manifest": [
            "sha256:6774e947917bf5893e46ec74b558d39fece7bc58fe4a4422ff4414294bcfd319"
          ],
          "docker.manifest.digest": [
            "sha256:6774e947917bf5893e46ec74b558d39fece7bc58fe4a4422ff4414294bcfd319"
          ],
          "docker.manifest.type": [
            "application/vnd.oci.image.manifest.v1+json"
          ],
          "docker.repoName": [
            "pipeline-lab"
          ],
          "oci.artifact.type": [
            "application/vnd.docker.attestation.manifest.v1+json"
          ],
          "sha256": [
            "6774e947917bf5893e46ec74b558d39fece7bc58fe4a4422ff4414294bcfd319"
          ],
          "subject": [
            "sha256:dd6b050b8ec46f7d46c37a232e49b250b788dabd89d115d8645c1fcc28b8d057"
          ]
        }
      },
      {
        "path": "docker-release-local/pipeline-lab/0.1.2/list.manifest.json",
        "type": "file",
        "size": 856,
        "created": "2026-12-13T13:38:51.453Z",
        "modified": "2026-12-13T13:38:51.453Z",
        "sha1": "7ae9fb1b89f1e2d77e7d8843921a824d8b4347d2",
        "sha256": "77b8da3b24e51be11b65890f0e3f4c5c77c78ad73ea0ea2bd552e75516de807f",
        "md5": "e2036afebf7d17d135a6e6b16d4a7a3b",
        "props": {
          "artifactory.content-type": [
            "application/vnd.oci.image.index.v1+json"
          ],
          "docker.manifest": [
            "0.1.2"
          ],
          "docker.manifest.digest": [
            "sha256:77b8da3b24e51be11b65890f0e3f4c5c77c78ad73ea0ea2bd552e75516de807f"
          ],
          "docker.manifest.type": [
            "application/vnd.oci.image.index.v1+json"
          ],
          "docker.repoName": [
            "pipeline-lab"
          ],
          "sha256": [
            "77b8da3b24e51be11b65890f0e3f4c5c77c78ad73ea0ea2bd552e75516de807f"
          ]
        }
      }
    ]
```

![alt text](image/image-32.png)

</details>

Для деплоя поменял в deploy/docker-compose.yaml образ на запушеный в релиз репо - спуллился и запустился нужный образ
```yaml
- image: localhost:8081/docker/thatsrightimkiryu/pipeline-lab:0.1.1
+ image: localhost:8081/docker-release-local/pipeline-lab:0.1.2
```

<p align="center">
      <img src="image/image-33.png" width="50%">
    </p>


Несмотря на тег образа 0.1.2 приложение возвращает sha-f0d1f8c, так как APP_VERSION задаётся при сборке, а promotion сохраняет содержимое образа без изменений


## Задание 7
Для новой версии, которую хотим откатывать попробуем добавить новое поле в ответе, чтобы отличить версии приложений наглядно

Текущий ответ по / от приложения

![alt text](image/image-37.png)

В путь / добавим новое поле для app.py `@app.get("/")`
```python
- return jsonify(service="demo-app", version=APP_VERSION)
+ return jsonify(service="demo-app", version=APP_VERSION, feature_toggle=True)
```

Заупшим новую версию

<p align="center">
      <img src="image/image-34.png" width="50%">
    </p>

Затем пулим релизный образ в стейджинг репозиторий

![alt text](image/image-35.png)

Сборка в CI заняла 57с

![alt text](image/image-40.png)

И делаем промоушен в релизный репозиторий

![alt text](image/image-36.png)

Подкладываем в docker-compose нужный образ 0.1.3
```yaml
- image: localhost:8081/docker-release-local/pipeline-lab:0.1.2
+ image: localhost:8081/docker-release-local/pipeline-lab:0.1.3
```

Перезапустив докер, получим ответ с новым поле feature_toggle: true

![alt text](image/image-38.png)

ИНЦИДЕНТ!!! Откатываем через `docker compose -f deploy/docker-compose.yml up -d`, делается recreate

![alt text](image/image-39.png)

Откат занял 10 секунд в данном случае

Если сравнивать с выпуском новой версии, то  выпуск новой версии это
- Коммит изменений
- Пуш нового тега
- Сборка 50с+
- Пулл в стейджинг и промоушен в релиз
- Подмена образа в docker-compose

Суммарно 5м+.
По сравнению с откатом - это подмена образа в докере + откат: суммарно до минуты
Если бы не было сохраненного образа локально или в нашем artifactory, то нужно было пройти полностью цикл выпуса версии, что замедило бы откат. При этом повторная сборка не гарантировала бы, что образ был бы идентичен предыдущему до инцидента

Тег latest бы в данном случае не помог для отката, так как он постоянно обновляется и указывает на последнюю, но необязательно стабильную версию. Для этого мы делали версионирование через sem ver



## Задание 8

Повторим то, что я делал два задания подряд...

Добавляю коммит с отчетами и вешаю тег v1.0.0 для этой версии

Дропнем broken.yaml

![alt text](image/image-44.png)

![alt text](image/image-42.png)

Тегируем и пушим новую версию

![alt text](image/image-47.png)

Пайплайн зеленый, из воркфлоу только CI без broken

![alt text](image/image-48.png)

Релиз с тегом собрался https://github.com/ThatsRightImKiryu/pipeline-lab/tags

![alt text](image/image-46.png)


Все шаги пройдены

![alt text](image/image-49.png)

Проводим образ через промоушен

Пулим образ, пушим в стейджинг

![alt text](image/image-50.png)

Кэш в artifactory присутствует

<p align="center">
      <img src="image/image-54.png" width="50%">
    </p>


Проводим промоушен в релиз

![alt text](image/image-52.png)

Меняем образ в докер композе
```yaml
- image: localhost:8081/docker-release-local/pipeline-lab:0.1.3
+ image: localhost:8081/docker-release-local/pipeline-lab:1.0.0
```

Получаем нужную версию на приложении

![alt text](image/image-53.png)

Вместо trivyignore был сделана почина докер образа

