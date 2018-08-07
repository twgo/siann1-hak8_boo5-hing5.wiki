檔案kah對應句數、時間
```

from 臺灣言語服務.models import 訓練過渡格式

tsu = {}
ku = {}
for a in 訓練過渡格式.objects.all():
    print(a)
    for thiann in a.聽拍:
        try:
            tsu[a.影音所在] += thiann['結束時間'] - thiann['開始時間']
            ku[a.影音所在] += 1
        except KeyError:
            tsu[a.影音所在] = thiann['結束時間'] - thiann['開始時間']
            ku[a.影音所在] = 1

for k, v in sorted(tsu.items()):
    print(k.split('/')[-1], ku[k], v)
```