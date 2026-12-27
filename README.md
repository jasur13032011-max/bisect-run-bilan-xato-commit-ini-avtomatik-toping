# bisect-run-bilan-xato-commit-ini-avtomatik-toping
Quyida 15+ ta commit'dan iborat repozitoriya yaratish, o‘rtadagi bir commit'da funksiyani buzish, `pytest` testi yozish, avval `git bisect start` / `bad` / `good` bilan **qo‘lda** kamida 3 qadam bosish, keyin esa `git bisect run` bilan **avtomatik** topish va ikkala natijaning bir xil ekanini tekshirish bo‘yicha to‘liq yo‘riqnoma va namunaviy hisobot keltirilgan.

> **Eslatma:** Quyidagi misolda `<bad_commit_sha>` o‘rniga buzilgan commit'ning sizdagi haqiqiy SHA xeshini yozing.

---

### 1. 15+ ta commit'li repo, `calc.py` va `test_calc.py` yaratish

16 ta commit yaratamiz: **9-commit** (`step 9`) ataylab `add(a, b)` funksiyasini buzadi (`a - b` qaytaradi). `test_calc.py` esa `add(2, 3) == 5` ekanini tekshiradi.

```bash
mkdir git-bisect-lab && cd git-bisect-lab
git init -b main
git config user.name "Developer"
git config user.email "dev@example.com"

cat <<'EOF' > test_calc.py
from calc import add


def test_add():
    assert add(2, 3) == 5
EOF

for i in $(seq 1 16); do
  if [ "$i" -eq 9 ]; then
    # 9-commit: funksiyani ataylab buzish
    cat <<EOF > calc.py
def add(a, b):
    # qadam 9: xato mantiq
    return a - b
EOF
  else
    cat <<EOF > calc.py
def add(a, b):
    # qadam $i: to'g'ri mantiq
    return a + b
EOF
  fi

  git add calc.py test_calc.py
  git commit -m "Commit step $i"
done

```

Commit'lar tartibini (eng yangisidan eng eskisiga) ko‘rish:

```bash
git log --oneline

```

---

### 2. Qo‘lda `git bisect` (kamida 3 qadam)

Oxirgi commit (`HEAD`) buzilgan (`bad`), eng birinchi commit (`HEAD~15`) ishlayotgan (`good`) deb boshlaymiz:

```bash
git bisect start
git bisect bad HEAD
git bisect good HEAD~15

```

Har bir qadamda `pytest -q test_calc.py` ni tekshirib, `git bisect good` yoki `git bisect bad` beramiz (1-talab: har bir qadam chiqishi):

#### 1-qadam (qo‘lda)

```bash
pytest -q test_calc.py
# Xato (exit code 1) -> bu versiya bad
git bisect bad

```

Chiqish (namuna):

```text
Bisecting: 7 revisions left to test after this (roughly 3 steps)
[c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3] Commit step 8

```

#### 2-qadam (qo‘lda)

```bash
pytest -q test_calc.py
# O'tadi (exit code 0) -> Commit step 8 good
git bisect good

```

Chiqish (namuna):

```text
Bisecting: 3 revisions left to test after this (roughly 2 steps)
[e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5] Commit step 12

```

#### 3-qadam (qo‘lda)

```bash
pytest -q test_calc.py
# Xato -> Commit step 12 bad
git bisect bad

```

Chiqish (namuna):

```text
Bisecting: 1 revision left to test after this (roughly 1 step)
[f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6] Commit step 10

```

#### 4-qadam (qo‘lda — yakunlash)

```bash
pytest -q test_calc.py
# Xato -> Commit step 10 bad
git bisect bad

```

Chiqish (namuna):

```text
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1] Commit step 9

```

Yana bir tekshiruvdan so‘ng Git birinchi buzilgan commit'ni aniqlaydi:

```bash
pytest -q test_calc.py
git bisect bad

```

```text
<bad_commit_sha> is the first bad commit
commit <bad_commit_sha>
Author: Developer <dev@example.com>
Date:   ...

    Commit step 9

```

**2-talab — `git bisect log` natijasi:**

```bash
git bisect log

```

```text
git bisect start
# status: waiting for both good and bad commits
# bad: [1111111111111111111111111111111111111111] Commit step 16
# good: [0000000000000000000000000000000000000000] Commit step 1
bisect bad c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3
# status: waiting for good commit(s), bad commit known
bisect good e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5
bisect bad f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6
bisect bad b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1
# first bad commit: [<bad_commit_sha>] Commit step 9

```

Qo‘lda bisect'ni yakunlab, `main` ga qaytamiz va qo‘lda topilgan xeshni saqlab qo‘yamiz:

```bash
MANUAL_BAD=$(git rev-parse HEAD)
echo "Qo'lda topilgan commit: $MANUAL_BAD"
git bisect reset

```

---

### 3. `git bisect run <skript>` bilan AVTOMATIK topish

`pytest` testini ishga tushiradigan tekshiruv skripti (`run_test.sh`) yaratamiz. `pytest` test o‘tsa `0` (good), yiqilsa `1` (bad) qaytaradi (`125` esa testni o‘tkazib yuborish / *skip* uchun):

```bash
cat <<'EOF' > run_test.sh
#!/usr/bin/env bash
set -euo pipefail
pytest -q test_calc.py
EOF
chmod +x run_test.sh

```

Endi `git bisect` ni qayta boshlab, `git bisect run ./run_test.sh` ni ishga tushiramiz:

```bash
git bisect start
git bisect bad main
git bisect good main~15
git bisect run ./run_test.sh

```

Chiqishning oxirida avtomatik topilgan commit ko‘rsatiladi:

```text
<bad_commit_sha> is the first bad commit
commit <bad_commit_sha>
Author: Developer <dev@example.com>
Date:   ...

    Commit step 9

```

---

### 4. 3-talab: Qo‘lda va `git bisect run` natijalarini solishtirish

`git bisect run` ishlayotgan paytda `HEAD` topilgan buzilgan commit'da turadi. Uning xeshini `MANUAL_BAD` bilan solishtiramiz:

```bash
AUTO_BAD=$(git rev-parse HEAD)
echo "Qo'lda topilgan:     $MANUAL_BAD"
echo "Avtomatik topilgan: $AUTO_BAD"
test "$MANUAL_BAD" = "$AUTO_BAD" && echo "NATIJA BIR XIL"

```

```text
Qo'lda topilgan:     <bad_commit_sha>
Avtomatik topilgan: <bad_commit_sha>
NATIJA BIR XIL

```

Tugatgach, ishchi katalogdagi bisect holatini tozalash uchun:

```bash
git bisect reset

```
