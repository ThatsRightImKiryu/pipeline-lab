# Занятие 2

## Задание 1

Замеры скорости будем мерить относительно запусков без него

История последних 3 запусков

<p align="center">
  <img src="image-1.png" width="100%">
</p>

<p align="center">
  <img src="image-2.png" width="50%">
</p>

<p align="center">
  <img src="image-3.png" width="100%">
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
  <img src="image-4.png" width="100%">
</p>

Теперь можно сказать более стабильны 9с в замерах

<p align="center">
  <img src="image-5.png" width="100%">
</p>

<p align="center">
  <img src="image-7.png" width="100%">
</p>

<p align="center">
  <img src="image-8.png" width="100%">
</p>

### Часть Б

В рамках задания необходимо разделить джобу билд на 2 шага, чтобы на этапе билда

Получается из джоба build с run ручным запуском через CLI две такие джобы, дополнительно используя cache-from, cache-to через GitHub Actions

```
      - name: Set buildx
        uses: docker/setup-buildx-action@v3

      - name: Build image with Buildx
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
  <img src="image-9.png" width="100%">
</p>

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
          images: ghcr.io/thatsrightimkiryu/pipeline-lab
          tags: |
            type=sha,priority=300
            type=semver,pattern={{version}}
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
```

Теперь для новой сборки и штатного пуша будет такой хэш, можно поглядеть в приложении

<p align="center">
  <img src="image-10.png" width="50%">
</p>

Выполним пуш релиза(тегированного коммита с sem ver)

<p align="center">
  <img src="image-12.png" width="50%">
</p>

<p align="center">
  <img src="image-11.png" width="50%">
</p>

Образ собрался в релизах репозитория. Я чуток игрался с тегом 0.1.0, думаю некритично, если будет 0.1.1 вместо этого. В любом случае релиз собрался

<p align="center">
  <img src="image-13.png" width="100%">
</p>

Для проверки sem ver образа необходимо подменить docker-compose
```yaml
 services:
   app:
    image: localhost:8081/docker/thatsrightimkiryu/pipeline-lab:0.1.1
```

Тогда получим "релизную версию" приложения локально

<p align="center">
  <img src="image-14.png" width="50%">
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

`setuptools>=78.1.1`
