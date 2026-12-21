<img src="https://my-badges.github.io/my-badges/fix-3.png" alt="I did 3 sequential fixes." title="I did 3 sequential fixes." width="128">
<strong>I did 3 sequential fixes.</strong>
<br><br>

Commits:

- <a href="https://github.com/HorebZ/Planche/commit/99d492f85bc2fa68b2f65f74aabf77042e396375">99d492f</a>: fix: keep each diff file at its full height so the diff panel scrolls

Factory-Job: wmxt58rfj15f
- <a href="https://github.com/HorebZ/Planche/commit/f459067b41565785221ca06e9ab866106ecd6e9d">f459067</a>: fix: hold each reviewed box until its own call to github settles

Checking a second file before the first one was confirmed lost its mark when
the detail reloaded: the optimistic marks lived as long as one copy of the
files. Each mark now stays until its own call fails, or until the files
come back after it was confirmed.

Factory-Job: wmxt4yp86128
- <a href="https://github.com/HorebZ/Planche/commit/a3719964c021947f84849b6a58f479fde4d168a6">a371996</a>: fix: tie the reviewed box to its label

Factory-Job: wmxt4m35jz6


Created by <a href="https://github.com/my-badges/my-badges">My Badges</a>