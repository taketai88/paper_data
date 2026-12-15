# paper_data

論文で使った MAESTRO 多流体 MHD (MFMHD) の 3 次元計算結果。
3-D multifluid MHD (MFMHD) results from MAESTRO used in the paper.

## 構成 / Layout

```
paper_data/
├── grid3d                      格子ファイル (全ケース共通) / grid file (common to all cases)
├── mf_case1/result_3d001100000     物理量 / plasma variables
├── mf_case1/magresult_3d001100000  磁場 / magnetic field
├── ...
└── mf_case9/...
```

| Case | フォルダ / folder | loop | Pdyn [nPa] | 変えた条件 / changed condition |
|---|---|---|---|---|
| 1 | mf_case1 | 001100000 | 2.05 | 基準 / reference |
| 2 | mf_case2 | 000400000 | 2.05 | B 弱 / low B |
| 3 | mf_case3 | 001500000 | 2.05 | B 強 / high B |
| 4 | mf_case4 | 000500000 | 2.05 | N 小・V 極大 / low N, extreme V |
| 5 | mf_case5 | 001100000 | 3.00 | N 大 / high N |
| 6 | mf_case6 | 001100000 | 3.00 | V 大 / high V |
| 7 | mf_case7 | 001500000 | 3.00 | N 小・V 極大 / low N, extreme V |
| 8 | mf_case8 | 001200000 | 0.61 | N 小 / low N |
| 9 | mf_case9 | 000400000 | 0.61 | V 小 / low V |

## 読み方 / How to read

plottools2 の modules を使う / use the modules in plottools2:

```python
from modules import species, grid3d, data3d
sp = species.Species(ionIDs=[1, 2, 3, 4, 5])
g = grid3d.Grid3d(rplanet=3400); g.loadgrid('paper_data/grid3d')
d = data3d.Data3d(); d.set_gridnumber(g.nxyz); d.set_mode('MFMHD', nspecies=sp.nspecies)
d.loaddata('paper_data/mf_case1/result_3d001100000')   # magresult_3d も自動で読む / magresult is read automatically
```

大きなファイルは Git LFS で管理している。取得するには `git lfs install` の後に clone する。
Large files are stored with Git LFS; run `git lfs install` before cloning.
