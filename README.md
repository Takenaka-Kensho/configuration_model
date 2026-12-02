# configuration_model
## データについて
- eqdata...平行磁場のデータ。TASK/EQの出力データなので、IGSでの計算時は`FILE_TYPE=3`に設定する。
- profile...平衡分布のデータ。

## circular-boundary MHD equilibrium
**最外殻磁気面が円形の、MHD平衡を満たす配位**
- CBCパラメータに準拠、定数はDIII-D放電の典型的なパラメータを使用(Falchetto+ PPCF 2008など)
  - B_T = 1.91 T
  - R_center = 1.71 m
  - a = 0.625 m (i.e. inverse aspect ratio (epsilon) = 0.3655)
  - T_i_ref = T_e_ref = 2.0 keV
  - 密度がベータとともに変化すると仮定

- プロファイルについて \
  ここでのxは規格化ポロイダルフラックスの平方根
  - n,T分布はexp(tanh)により解析的に定義(GKNETのマニュアルの通り)
    $$n_s \propto \exp(R_0/L_{ns} \times \epsilon \Delta_r \tanh((x-0.5)/\Delta_r))$$
    $$T_s \propto \exp(R_0/L_{Ts} \times \epsilon \Delta_r \tanh((x-0.5)/\Delta_r))$$
    ($R_0/L_{ns} = 6.92,~R_0/L_{Ts} = 2.23,~\Delta_r = 0.30$)

  - q分布はq_a, q_bにより解析的に定義(q_a=2.18, q_b=0.85)
    $$q = (q_b + q_a x^2)/(1-x^2 \epsilon^2)^{1/2}$$

- R_centerにおけるトロイダル磁場B_Tと、磁気軸における磁場B_axは異なることに注意
- ファイル名のbeta-iの後ろの数値がGKNETで設定する`beta`の値に対応(1d-2ならイオンベータが1%を意味)