# Dataset Notes, Acquisition Details, and Input Column Reference

*Last updated: 2026-11-28*

This document records important usage details for the thermal-map dataset that are
not obvious from the raw `.pkl` files, including the **meaning of every input
column**, the **thermal-imaging setup**, and the **synchronization** between
performance metrics and thermal frames. It is intended to let future researchers
use the data correctly without having to contact the authors.

If anything here is unclear, please refer to the dataset paper and the imaging
paper cited at the bottom, or open an issue on the repository.

---

## 1. How the data is organized

Each `.pkl` file is a Python dictionary with two keys, `"input"` and `"output"`:

- `"output"` — a 3D array of thermal maps, `(N, H, W)`, where `N` indexes the data
  point and each `H × W` map holds temperature values in **degrees Celsius**.
- `"input"` — the model input for each data point. Depending on the processor, the
  input is either a **single feature vector** per data point, `(N, C)`, or a
  **time series** of feature vectors per data point, `(N, T, C)`.

**Indices are zero-based and refer to the last dimension (`C`) of `"input"`.** The
column order below is the order stored in that last dimension.

Representative sample sizes in the public repository are `N = 100` per file; the
complete datasets are available on request.

| File prefix | Input layout | Columns `C` | Map `H × W` (px) |
|-------------|--------------|-------------|------------------|
| `CPU_i7_*`        | feature vector `(N, 170)`      | 170 | 185 × 154 |
| `CPU_i5_*`        | feature vector `(N, 80)`       | 80  | 177 × 166 |
| `CPU_R7_4800U`    | time series `(N, T, 158)`      | 158 | 223 × 280 |
| `GPU_RTX_4060`    | time series `(N, T, 53)`       | 53  | 250 × 240 |
| `TPU_Google_Edge` | feature vector `(N, 31)`       | 31  | 256 × 244 |

---

## 2. Thermal imaging and synchronization

- **Spatial resolution:** the thermal camera resolves **50 micrometers per pixel**.
  For example, each Intel i7-8650U thermal map is 185 × 154 pixels, i.e. roughly
  9.25 × 7.70 mm of die area.
- **Cropping / coverage:** the thermal images are **cropped to the processor
  region**. For the Intel i7-8650U, the Intel UHD Graphics 620 GPU is **integrated
  into the processor die**, so there is *no* separate GPU-chip image missing from
  the dataset — the integrated GPU is within the captured processor region.
- **Synchronous capture (60 Hz):** performance metrics and thermal images are
  designed to be collected **synchronously at 60 Hz**. The camera provides a
  synchronization signal through an I/O module to coordinate metric collection with
  image capture. Each input metric row therefore represents a measurement **aligned
  with the corresponding thermal frame**.
- **Timing offset:** the two acquisition paths (metric logging and image capture)
  may introduce a small **systematic timing offset**, which is expected to be
  minor. Researchers doing short-horizon / next-frame hot-spot prediction should be
  aware of this when deciding whether to include counters that could lead or lag the
  temperature response.
- **Imaging setup reference:** the imaging platform and synchronization mechanism
  are described in **Section 3** of the RealMaps paper (see References).

---

## 3. Input column reference

All indices below are zero-based and index the last dimension of `"input"`.

### 3.1 Intel i7-8650U — `CPU_i7_*` (170 columns)

`Core0` through `Core7` are the eight logical processors (hardware threads) of the
4-core / 8-thread CPU. Each `CoreN` block has 16 fields in the order
`EXEC, IPC, FREQ, AFREQ, L3MISS, L2MISS, L3HIT, L2HIT, L3MPI, L2MPI, C0res%,
C1res%, C3res%, C6res%, C7res%, TEMP`.

```
0:   System/INST
1:   System/ACYC
2:   System/TIME(ticks)
3:   System/PhysIPC
4:   System/PhysIPC%
5:   System/INSTnom
6:   System/INSTnom%
7:   System Core C-States/C0res%
8:   System Pack C-States/C2res%
9:   System Pack C-States/C3res%
10:  System Pack C-States/C6res%
11:  System Pack C-States/C7res%
12:  System Pack C-States/C8res%
13:  System Pack C-States/C9res%
14:  System Pack C-States/C10res%
15:  System/Proc Energy (Joules)
16:  Socket0/EXEC
17:  Socket0/IPC
18:  Socket0/FREQ
19:  Socket0/AFREQ
20:  Socket0/L3MISS
21:  Socket0/L2MISS
22:  Socket0/L3HIT
23:  Socket0/L2HIT
24:  Socket0/L3MPI
25:  Socket0/L2MPI
26:  Socket0/READ
27:  Socket0/WRITE
28:  Socket0/TEMP
29:  SKT0 Core C-State/C0res%
30:  SKT0 Core C-State/C1res%
31:  SKT0 Core C-State/C3res%
32:  SKT0 Core C-State/C6res%
33:  SKT0 Core C-State/C7res%
34:  SKT0 Package C-State/C2res%
35:  SKT0 Package C-State/C3res%
36:  SKT0 Package C-State/C6res%
37:  SKT0 Package C-State/C7res%
38:  SKT0 Package C-State/C8res%
39:  SKT0 Package C-State/C9res%
40:  SKT0 Package C-State/C10res%
41:  Proc Energy (Joules)/SKT0
42:  Core0 (Socket 0)/EXEC
43:  Core0 (Socket 0)/IPC
44:  Core0 (Socket 0)/FREQ
45:  Core0 (Socket 0)/AFREQ
46:  Core0 (Socket 0)/L3MISS
47:  Core0 (Socket 0)/L2MISS
48:  Core0 (Socket 0)/L3HIT
49:  Core0 (Socket 0)/L2HIT
50:  Core0 (Socket 0)/L3MPI
51:  Core0 (Socket 0)/L2MPI
52:  Core0 (Socket 0)/C0res%
53:  Core0 (Socket 0)/C1res%
54:  Core0 (Socket 0)/C3res%
55:  Core0 (Socket 0)/C6res%
56:  Core0 (Socket 0)/C7res%
57:  Core0 (Socket 0)/TEMP
58:  Core1 (Socket 0)/EXEC
59:  Core1 (Socket 0)/IPC
60:  Core1 (Socket 0)/FREQ
61:  Core1 (Socket 0)/AFREQ
62:  Core1 (Socket 0)/L3MISS
63:  Core1 (Socket 0)/L2MISS
64:  Core1 (Socket 0)/L3HIT
65:  Core1 (Socket 0)/L2HIT
66:  Core1 (Socket 0)/L3MPI
67:  Core1 (Socket 0)/L2MPI
68:  Core1 (Socket 0)/C0res%
69:  Core1 (Socket 0)/C1res%
70:  Core1 (Socket 0)/C3res%
71:  Core1 (Socket 0)/C6res%
72:  Core1 (Socket 0)/C7res%
73:  Core1 (Socket 0)/TEMP
74:  Core2 (Socket 0)/EXEC
75:  Core2 (Socket 0)/IPC
76:  Core2 (Socket 0)/FREQ
77:  Core2 (Socket 0)/AFREQ
78:  Core2 (Socket 0)/L3MISS
79:  Core2 (Socket 0)/L2MISS
80:  Core2 (Socket 0)/L3HIT
81:  Core2 (Socket 0)/L2HIT
82:  Core2 (Socket 0)/L3MPI
83:  Core2 (Socket 0)/L2MPI
84:  Core2 (Socket 0)/C0res%
85:  Core2 (Socket 0)/C1res%
86:  Core2 (Socket 0)/C3res%
87:  Core2 (Socket 0)/C6res%
88:  Core2 (Socket 0)/C7res%
89:  Core2 (Socket 0)/TEMP
90:  Core3 (Socket 0)/EXEC
91:  Core3 (Socket 0)/IPC
92:  Core3 (Socket 0)/FREQ
93:  Core3 (Socket 0)/AFREQ
94:  Core3 (Socket 0)/L3MISS
95:  Core3 (Socket 0)/L2MISS
96:  Core3 (Socket 0)/L3HIT
97:  Core3 (Socket 0)/L2HIT
98:  Core3 (Socket 0)/L3MPI
99:  Core3 (Socket 0)/L2MPI
100: Core3 (Socket 0)/C0res%
101: Core3 (Socket 0)/C1res%
102: Core3 (Socket 0)/C3res%
103: Core3 (Socket 0)/C6res%
104: Core3 (Socket 0)/C7res%
105: Core3 (Socket 0)/TEMP
106: Core4 (Socket 0)/EXEC
107: Core4 (Socket 0)/IPC
108: Core4 (Socket 0)/FREQ
109: Core4 (Socket 0)/AFREQ
110: Core4 (Socket 0)/L3MISS
111: Core4 (Socket 0)/L2MISS
112: Core4 (Socket 0)/L3HIT
113: Core4 (Socket 0)/L2HIT
114: Core4 (Socket 0)/L3MPI
115: Core4 (Socket 0)/L2MPI
116: Core4 (Socket 0)/C0res%
117: Core4 (Socket 0)/C1res%
118: Core4 (Socket 0)/C3res%
119: Core4 (Socket 0)/C6res%
120: Core4 (Socket 0)/C7res%
121: Core4 (Socket 0)/TEMP
122: Core5 (Socket 0)/EXEC
123: Core5 (Socket 0)/IPC
124: Core5 (Socket 0)/FREQ
125: Core5 (Socket 0)/AFREQ
126: Core5 (Socket 0)/L3MISS
127: Core5 (Socket 0)/L2MISS
128: Core5 (Socket 0)/L3HIT
129: Core5 (Socket 0)/L2HIT
130: Core5 (Socket 0)/L3MPI
131: Core5 (Socket 0)/L2MPI
132: Core5 (Socket 0)/C0res%
133: Core5 (Socket 0)/C1res%
134: Core5 (Socket 0)/C3res%
135: Core5 (Socket 0)/C6res%
136: Core5 (Socket 0)/C7res%
137: Core5 (Socket 0)/TEMP
138: Core6 (Socket 0)/EXEC
139: Core6 (Socket 0)/IPC
140: Core6 (Socket 0)/FREQ
141: Core6 (Socket 0)/AFREQ
142: Core6 (Socket 0)/L3MISS
143: Core6 (Socket 0)/L2MISS
144: Core6 (Socket 0)/L3HIT
145: Core6 (Socket 0)/L2HIT
146: Core6 (Socket 0)/L3MPI
147: Core6 (Socket 0)/L2MPI
148: Core6 (Socket 0)/C0res%
149: Core6 (Socket 0)/C1res%
150: Core6 (Socket 0)/C3res%
151: Core6 (Socket 0)/C6res%
152: Core6 (Socket 0)/C7res%
153: Core6 (Socket 0)/TEMP
154: Core7 (Socket 0)/EXEC
155: Core7 (Socket 0)/IPC
156: Core7 (Socket 0)/FREQ
157: Core7 (Socket 0)/AFREQ
158: Core7 (Socket 0)/L3MISS
159: Core7 (Socket 0)/L2MISS
160: Core7 (Socket 0)/L3HIT
161: Core7 (Socket 0)/L2HIT
162: Core7 (Socket 0)/L3MPI
163: Core7 (Socket 0)/L2MPI
164: Core7 (Socket 0)/C0res%
165: Core7 (Socket 0)/C1res%
166: Core7 (Socket 0)/C3res%
167: Core7 (Socket 0)/C6res%
168: Core7 (Socket 0)/C7res%
169: Core7 (Socket 0)/TEMP
```

### 3.2 Intel i5-3337U — `CPU_i5_*` (80 columns)

`Core0` through `Core3` are the four logical processors (hardware threads) of the
2-core / 4-thread CPU.

```
0:  System/EXEC
1:  System/IPC
2:  System/FREQ
3:  System/AFREQ
4:  System/L3MISS
5:  System/L2MISS
6:  System/L3HIT
7:  System/L2HIT
8:  System/L3MPI
9:  System/L2MPI
10: System/READ
11: System/WRITE
12: System/INST
13: System/ACYC
14: System/PhysIPC
15: System/PhysIPC%
16: System/INSTnom
17: System/INSTnom%
18: System Pack C-States/C2res%
19: System Pack C-States/C3res%
20: System Pack C-States/C6res%
21: System Pack C-States/C7res%
22: System/Proc Energy (Joules)
23: Socket0/TEMP
24: Core0 (Socket 0)/EXEC
25: Core0 (Socket 0)/IPC
26: Core0 (Socket 0)/FREQ
27: Core0 (Socket 0)/AFREQ
28: Core0 (Socket 0)/L3MISS
29: Core0 (Socket 0)/L2MISS
30: Core0 (Socket 0)/L3HIT
31: Core0 (Socket 0)/L2HIT
32: Core0 (Socket 0)/L3MPI
33: Core0 (Socket 0)/L2MPI
34: Core0 (Socket 0)/C0res%
35: Core0 (Socket 0)/C1res%
36: Core0 (Socket 0)/C3res%
37: Core0 (Socket 0)/C6res%
38: Core0 (Socket 0)/C7res%
39: Core0 (Socket 0)/TEMP
40: Core1 (Socket 0)/EXEC
41: Core1 (Socket 0)/IPC
42: Core1 (Socket 0)/FREQ
43: Core1 (Socket 0)/AFREQ
44: Core1 (Socket 0)/L3MISS
45: Core1 (Socket 0)/L2MISS
46: Core1 (Socket 0)/L3HIT
47: Core1 (Socket 0)/L2HIT
48: Core1 (Socket 0)/L3MPI
49: Core1 (Socket 0)/L2MPI
50: Core1 (Socket 0)/C0res%
51: Core1 (Socket 0)/C1res%
52: Core2 (Socket 0)/EXEC
53: Core2 (Socket 0)/IPC
54: Core2 (Socket 0)/FREQ
55: Core2 (Socket 0)/AFREQ
56: Core2 (Socket 0)/L3MISS
57: Core2 (Socket 0)/L2MISS
58: Core2 (Socket 0)/L3HIT
59: Core2 (Socket 0)/L2HIT
60: Core2 (Socket 0)/L3MPI
61: Core2 (Socket 0)/L2MPI
62: Core2 (Socket 0)/C0res%
63: Core2 (Socket 0)/C1res%
64: Core2 (Socket 0)/C3res%
65: Core2 (Socket 0)/C6res%
66: Core2 (Socket 0)/C7res%
67: Core2 (Socket 0)/TEMP
68: Core3 (Socket 0)/EXEC
69: Core3 (Socket 0)/IPC
70: Core3 (Socket 0)/FREQ
71: Core3 (Socket 0)/AFREQ
72: Core3 (Socket 0)/L3MISS
73: Core3 (Socket 0)/L2MISS
74: Core3 (Socket 0)/L3HIT
75: Core3 (Socket 0)/L2HIT
76: Core3 (Socket 0)/L3MPI
77: Core3 (Socket 0)/L2MPI
78: Core3 (Socket 0)/C0res%
79: Core3 (Socket 0)/C1res%
```

### 3.3 AMD Ryzen 7 4800U — `CPU_R7_4800U` (158 columns)

Indices 0–41 are AMD uProf power and operating metrics. Indices 42–157 are sampled
PMU (performance monitoring unit) event counts.

```
0:   thread0-core-effective-frequency
1:   thread1-core-effective-frequency
2:   thread2-core-effective-frequency
3:   thread3-core-effective-frequency
4:   thread4-core-effective-frequency
5:   thread5-core-effective-frequency
6:   thread6-core-effective-frequency
7:   thread7-core-effective-frequency
8:   thread8-core-effective-frequency
9:   thread9-core-effective-frequency
10:  thread10-core-effective-frequency
11:  thread11-core-effective-frequency
12:  thread12-core-effective-frequency
13:  thread13-core-effective-frequency
14:  thread14-core-effective-frequency
15:  thread15-core-effective-frequency
16:  thread0-p-state
17:  thread1-p-state
18:  thread2-p-state
19:  thread3-p-state
20:  thread4-p-state
21:  thread5-p-state
22:  thread6-p-state
23:  thread7-p-state
24:  thread8-p-state
25:  thread9-p-state
26:  thread10-p-state
27:  thread11-p-state
28:  thread12-p-state
29:  thread13-p-state
30:  thread14-p-state
31:  thread15-p-state
32:  socket0-package-power
33:  core0-power
34:  core1-power
35:  core2-power
36:  core3-power
37:  core4-power
38:  core5-power
39:  core6-power
40:  core7-power
41:  socket0-temperature
42:  fp_retired_ser_ops.sse_ctrl_ret
43:  fp_retired_ser_ops.x87_ctrl_ret
44:  ls_bad_status2.stli_other
45:  ls_locks.non_spec_lock
46:  ls_locks.spec_lock_hi_spec
47:  ls_locks.spec_lock_lo_spec
48:  fp_disp_faults.ymm_spill_fault
49:  ls_dispatch.ld_dispatch
50:  ls_dispatch.ld_st_dispatch
51:  ls_dispatch.store_dispatch
52:  ls_int_taken
53:  ls_stlf
54:  ls_mab_alloc.dc_prefetcher
55:  ls_mab_alloc.loads
56:  ls_mab_alloc.stores
57:  ls_refills_from_sys.ls_mabresp_lcl_cache
58:  ls_refills_from_sys.ls_mabresp_lcl_dram
59:  ls_refills_from_sys.ls_mabresp_lcl_l2
60:  ls_l1_d_tlb_miss.all
61:  ls_l1_d_tlb_miss.tlb_reload_2m_l2_hit
62:  ls_l1_d_tlb_miss.tlb_reload_2m_l2_miss
63:  ls_l1_d_tlb_miss.tlb_reload_4k_l2_hit
64:  ls_l1_d_tlb_miss.tlb_reload_4k_l2_miss
65:  ls_l1_d_tlb_miss.tlb_reload_coalesced_page_hit
66:  ls_l1_d_tlb_miss.tlb_reload_coalesced_page_miss
67:  ls_misal_accesses
68:  ls_pref_instr_disp
69:  ls_pref_instr_disp.prefetch
70:  ls_pref_instr_disp.prefetch_w
71:  ls_inef_sw_pref.data_pipe_sw_pf_dc_hit
72:  ls_inef_sw_pref.mab_mch_cnt
73:  ls_sw_pf_dc_fill.ls_mabresp_lcl_dram
74:  ls_sw_pf_dc_fill.ls_mabresp_lcl_cache
75:  ls_sw_pf_dc_fill.ls_mabresp_lcl_l2
76:  ls_hw_pf_dc_fill.ls_mabresp_lcl_cache
77:  ls_hw_pf_dc_fill.ls_mabresp_lcl_dram
78:  ls_hw_pf_dc_fill.ls_mabresp_lcl_l2
79:  ls_not_halted_cyc
80:  ic_cache_fill_l2
81:  ic_cache_fill_sys
82:  bp_l1_tlb_miss_l2_tlb_miss
83:  bp_l1_btb_correct
84:  bp_l2_btb_correct
85:  bp_de_redirect
86:  bp_l1_tlb_fetch_hit
87:  de_dis_uop_queue_empty_di0
88:  de_dis_uops_from_decoder
89:  de_dis_uops_from_decoder.decoder_dispatched
90:  de_dis_dispatch_token_stalls1.fp_misc_rsrc_stall
91:  de_dis_dispatch_token_stalls1.int_phy_reg_file_token_stall
92:  de_dis_dispatch_token_stalls1.int_sched_misc_token_stall
93:  de_dis_uops_from_decoder.opcache_dispatched
94:  de_dis_dispatch_token_stalls1.load_queue_token_stall
95:  de_dis_dispatch_token_stalls1.store_queue_token_stall
96:  de_dis_dispatch_token_stalls1.taken_branch_buffer_rsrc_stall
97:  de_dis_dispatch_token_stalls0.agsq_token_stall
98:  de_dis_dispatch_token_stalls0.alsq1_token_stall
99:  de_dis_dispatch_token_stalls0.alsq2_token_stall
100: de_dis_dispatch_token_stalls0.alsq3_0_token_stall
101: de_dis_dispatch_token_stalls0.alu_token_stall
102: de_dis_dispatch_token_stalls1.fp_sch_rsrc_stall
103: de_dis_dispatch_token_stalls0.retire_token_stall
104: de_dis_dispatch_token_stalls0.sc_agu_dispatch_stall
105: de_dis_dispatch_token_stalls1.fp_reg_file_rsrc_stall
106: ex_ret_instr
107: ex_ret_cops
108: ex_ret_brn
109: ex_ret_brn_misp
110: ex_ret_brn_tkn
111: ex_ret_brn_tkn_misp
112: ex_ret_brn_far
113: ex_ret_near_ret
114: ex_ret_near_ret_mispred
115: ex_ret_cond
116: ex_div_busy
117: ex_div_count
118: ex_ret_brn_ind_misp
119: ex_ret_fus_brnch_inst
120: l2_request_g1.all_no_prefetch
121: l2_request_g1.cacheable_ic_read
122: l2_request_g1.change_to_x
123: l2_request_g1.group2
124: l2_request_g1.l2_hw_pf
125: l2_request_g1.ls_rd_blk_c_s
126: l2_request_g1.rd_blk_l
127: l2_request_g1.rd_blk_x
128: l2_request_g2.group1
129: l2_request_g2.ls_rd_sized_nc
130: l2_cache_req_stat.ic_access_in_l2
131: l2_cache_req_stat.ic_dc_hit_in_l2
132: l2_cache_req_stat.ic_dc_miss_in_l2
133: l2_cache_req_stat.ic_fill_hit_s
134: l2_cache_req_stat.ic_fill_miss
135: l2_cache_req_stat.ls_rd_blk_cs
136: l2_cache_req_stat.ls_rd_blk_l_hit_s
137: l2_cache_req_stat.ls_rd_blk_l_hit_x
138: l2_cache_req_stat.ls_rd_blk_x
139: l2_pf_hit_l2
140: l2_pf_miss_l2_hit_l3
141: l2_pf_miss_l2_l3
142: bp_dyn_ind_pred
143: fp_ret_sse_avx_ops.add_sub_flops
144: fp_disp_faults.xmm_fill_fault
145: fp_disp_faults.ymm_fill_fault
146: fp_ret_sse_avx_ops.mult_flops
147: bp_l1_tlb_miss_l2_hit
148: fp_ret_sse_avx_ops.all
149: fp_disp_faults.x87_fill_fault
150: fp_ret_sse_avx_ops.div_flops
151: fp_ret_sse_avx_ops.mac_flops
152: l2_cache_req_stat.ic_fill_hit_x
153: l2_request_g2.smc_inval
154: ls_ret_cpuid
155: ls_l1_d_tlb_miss.tlb_reload_1g_l2_miss
156: ls_l1_d_tlb_miss.tlb_reload_1g_l2_hit
157: fp_retired_ser_ops.sse_bot_ret
```

### 3.4 NVIDIA GeForce RTX 4060 — `GPU_RTX_4060` (53 columns)

Columns are `nvidia-smi` query fields. Encodings: performance states P0, P2, and P8
are stored as `0`, `2`, and `8`; compute capability 8.9 is stored as `89`; and
`N/A`, `Default`, and `Disabled` entries are encoded as `0`.

```
0:  temperature.gpu
1:  pstate
2:  fan.speed [%]
3:  gom.current
4:  gom.pending
5:  memory.total [MiB]
6:  memory.reserved [MiB]
7:  memory.used [MiB]
8:  memory.free [MiB]
9:  protected_memory.total [MiB]
10: protected_memory.used [MiB]
11: protected_memory.free [MiB]
12: compute_mode
13: compute_cap
14: utilization.gpu [%]
15: utilization.memory [%]
16: utilization.encoder [%]
17: utilization.decoder [%]
18: utilization.jpeg [%]
19: utilization.ofa [%]
20: clocks.current.graphics [MHz]
21: clocks.current.sm [MHz]
22: clocks.current.memory [MHz]
23: clocks.current.video [MHz]
24: encoder.stats.sessionCount
25: encoder.stats.averageFps
26: encoder.stats.averageLatency
27: ecc.mode.current
28: ecc.mode.pending
29: mig.mode.current
30: mig.mode.pending
31: gsp.mode.current
32: ecc.errors.corrected.volatile.device_memory
33: ecc.errors.corrected.volatile.dram
34: ecc.errors.corrected.volatile.register_file
35: ecc.errors.corrected.volatile.l1_cache
36: ecc.errors.corrected.volatile.l2_cache
37: ecc.errors.corrected.volatile.texture_memory
38: ecc.errors.corrected.volatile.cbu
39: ecc.errors.corrected.volatile.sram
40: ecc.errors.corrected.volatile.total
41: ecc.errors.uncorrected.volatile.device_memory
42: ecc.errors.uncorrected.volatile.dram
43: ecc.errors.uncorrected.volatile.register_file
44: ecc.errors.uncorrected.volatile.l1_cache
45: ecc.errors.uncorrected.volatile.l2_cache
46: ecc.errors.uncorrected.volatile.texture_memory
47: ecc.errors.uncorrected.volatile.cbu
48: ecc.errors.uncorrected.volatile.sram
49: ecc.errors.uncorrected.volatile.total
50: retired_pages.single_bit_ecc.count
51: retired_pages.double_bit.count
52: retired_pages.pending
```

### 3.5 Google Coral M.2 TPU — `TPU_Google_Edge` (31 columns)

Because the Edge TPU is a fixed-function accelerator, the inputs are **features of
the neural-network workloads** executed on the TPU (rather than real-time hardware
counters), and the output is the steady-state thermal map.

```
0:  image_size
1:  width_multiplier
2:  depth_multiplier
3:  pooling
4:  model_size
5:  onchip_used
6:  onchip_remain
7:  offchip_used
8:  total_op
9:  num_op_tpu
10: num_op_cpu
11: cnt_add
12: cnt_avgpl2d
13: cnt_concat
14: cnt_conv2d
15: cnt_depconv2d
16: cnt_full
17: cnt_l2norm
18: cnt_maxpl2d
19: cnt_mean
20: cnt_mul
21: cnt_pad
22: cnt_quant
23: cnt_reshape
24: cnt_sftmax
25: cnt_sub
26: cnt_redmax
27: cnt_relu
28: cnt_strslc
29: cnt_hardsw
30: inf_time
```

---

## References

- J. Lu and S. X.-D. Tan, "Thermal Map Dataset for Commercial Multi/Many Core
  CPU/GPU/TPU," *Proc. 2024 ACM/IEEE Int. Symp. on Machine Learning for CAD
  (MLCAD)*, 2024. DOI: 10.1145/3670474.3685963.
- RealMaps imaging / synchronization setup (see **Section 3**):
  <https://sheldonucr.github.io/published_papers/ml21_real_time_full.pdf>
