# Fuzzy_Inference_System_Sinyal_Investasi_Saham_Berbasis_Analisis_Teknikal
Assignment Artificial Intelligence (X)

Name : Arif Sudaryanto NRP : 6022251007

implementasi sederhana dari Fuzzy Rule-Based System untuk menghasilkan sinyal investasi saham berupa BUY, SELL, dan HOLD berdasarkan analisis teknikal. Sistem dibangun dengan mengacu pada konsep dalam paper “A Fuzzy Rule-Based System for Portfolio Selection Using Technical Analysis”, namun dalam bentuk yang lebih sederhana.

Data harga saham diambil menggunakan yfinance dan diolah menjadi beberapa indikator teknikal, yaitu Moving Average (MA4, MA9, MA18) untuk mendeteksi arah tren, Stochastic Oscillator (%K dan %D) untuk mengidentifikasi kondisi overbought dan oversold, serta ADX untuk mengukur kekuatan tren.

Selanjutnya, indikator tersebut diproses menggunakan Fuzzy Inference System (FIS) yang terdiri dari tahap fuzzification, rule evaluation, aggregation, dan defuzzification. Membership function digunakan untuk merepresentasikan ketidakpastian, sehingga keputusan tidak bersifat kaku seperti metode berbasis threshold.

Hasil dari sistem berupa sinyal trading yang divisualisasikan pada grafik harga saham, di mana titik BUY dan SELL ditandai sesuai dengan keputusan yang dihasilkan oleh sistem fuzzy.

Implementasi ini masih merupakan penyederhanaan dari paper asli, karena belum mencakup tahap fuzzy clustering dan optimasi portofolio, namun sudah mampu merepresentasikan konsep dasar pengambilan keputusan berbasis fuzzy logic dalam konteks investasi saham.
