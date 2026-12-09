# Li-S Host / Catalyst Screening

리튬황전지 폴리설파이드 셔틀 억제용 호스트·촉매 후보를 Materials Project 데이터로 1차 선별하는 코드입니다.
(인공지능재료설계 개인 프로젝트)

## 방법
전이금속 2원계(O, S, N, C, P) → E_hull ≤ 0.05 eV/atom → 실험 보고 구조 → band gap ≤ 0.1 eV → S·Li2S 반응 에너지 ≥ -0.1 eV/atom

## 실행
1. `LiS_host_screening.ipynb`를 Google Colab에서 엽니다.
2. Materials Project API key를 Colab Secrets(`MP_API_KEY`)에 저장합니다. key는 저장소에 올리지 않습니다.
3. 위에서부터 차례로 실행하면 `results/`에 표와 그림이 저장됩니다.

## 결과
| 단계 | 조성 수 |
|---|---|
| N0 전이금속 2원계 | 563 |
| N1 안정성 | 289 |
| N2 실험 보고 구조 | 211 |
| N3 전도성 | 171 |
| N4 반응성 | 13 |

통과한 13개를 문헌과 대조했습니다(코드 밖의 수작업 단계).
- 우선 후보 8개: CoS2, CuS2, Cr5S8, Ni3S4, Nb12O29, Ti7O13, Ti8O15, Ti9O17 (전도성을 모두 문헌으로 확인한 것은 아닙니다)
- 보류 2개: MnS2, NbS3 (결정 구조별 확인 필요)
- 제외 3개: Cr2O3, NiS2, Cr2S3 (실험상 절연체 또는 반도체)

사용 버전: pymatgen 2026.10.24, mp-api 0.47.2, matgl 4.2.0 (M3GNet-Eform-MP-2019.4.1)

## 한계
벌크 열역학 기준의 선별이며, 폴리설파이드 흡착 에너지와 촉매 활성은 계산하지 않았습니다.
알려진 호스트 물질 11개 중 CoS2만 통과할 만큼 기준이 엄격하며, 상위 10개 후보의 M3GNet 형성 에너지 평균 오차는 약 0.15 eV/atom이었습니다.

코드 작성에 LLM(Claude)의 도움을 받았습니다.
