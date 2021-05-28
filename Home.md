# Denoising of EDS data using MultiVariate Statistical Analysis

<pre>
pca.py      : EDS 전/후처리 관련 Class 정의
LG_EDS_1.py : 실제 활용 예시
LG_EDS_2.py : 실제 활용 예시
...
</pre>

## 1. 정의
```python
filename = 'D:/EDS_Data.hdf5'      # EDS HDF5 파일 위치
elements = ['Si', 'Al', 'O']       # EDS 원소 정의
xrays = ['Si_Ka', 'Al_Ka', 'O_Ka'] # 원소정량(wt%, at%)을 위한 픽 선택
kfactors = [1.000,1.002,1.240]     # 원소정량을 위한 k-ratio
x1=1.1574; y1=0.229621; x2=1.17511; y2=1.4721; linewidth=0.3875 # Line Profile용 ROI 지정 (pixel이 아닌 um, nm 등 EDS 데이터에 정의된 scale)
roi = (x1, y1, x2, y2, linewidth)
cmaps = [
          matplotlib.colors.LinearSegmentedColormap.from_list("", ["black", (1,1,0)]),
          matplotlib.colors.LinearSegmentedColormap.from_list("", ["black", (1,0,1)]),
          matplotlib.colors.LinearSegmentedColormap.from_list("", ["black", (0,1,1)])
        ]                          # 맵핑 이미지용 컬러맵 정의
```
* ROI 지정은 Gatan의 Digital Micrograph 등 Software 활용 추천<br />
* color map은 [MatPlotLib ColorMaps](https://matplotlib.org/stable/tutorials/colors/colormaps.html) 참조<br />
(상기 예시는 맞춤정의한 color map이며, cmaps = ['Reds','Blues','Greens'] 방식으로 지정 가능)

## 2. 실행
```powershell
D:\> python -i 실행파일폴더명/LG_EDS_2.py
========== intensity map ==========
(Si) before=1.796,      after=3.172
(Al) before=1.898,      after=1.981
(O ) before=2.965,      after=3.260
===================================
==========  weight  map  ==========
(Si) before=1.629,      after=2.619
(Al) before=2.157,      after=2.479
(O ) before=8.767,      after=14.440
===================================
==========  atomic  map  ==========
(Si) before=1.564,      after=2.588
(Al) before=2.035,      after=2.369
(O ) before=12.997,     after=21.206
===================================
========== thickness (intensity) ==========
(Si:mean,signle) before=17.616, after=17.673
(Si:std, signle) before=3.526,  after=3.450
(Si:mean,  pair) before=35.232, after=35.346
(Si:std,   pair) before=4.267,  after=4.061
(Al:mean,signle) before=17.833, after=17.576
(Al:std, signle) before=2.478,  after=2.150
(Al:mean,  pair) before=35.666, after=35.153
(Al:std,   pair) before=3.752,  after=3.231
(O ) cannot find peaks automatically...
===========================================
...
```
