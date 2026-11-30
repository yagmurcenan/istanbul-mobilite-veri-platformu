# 0001 Mimari: batch, streaming ve tablo formatı

Durum: Önerildi
Tarih: 27 Kasım 2026

## Bağlam
Aylık dosyalar batch olarak bronze, silver ve gold katmanlarından geçer. Geçiş olayları Kafka ve Structured Streaming ile aynı kataloğa yazılır. Tablo formatı Iceberg, katalog Polaris olur.

## Karar

Aylık rapor bir gün gecikmeyi kabul eder. Durak yoğunluğu en geç 5 dakikada güncellenir. DuckDB ve Spark aynı tabloları okur ve yazar.

## Gerekçe

<!-- Ölçülebilir ihtiyaçlar ve elenen seçenekler. -->

## Sonuçlar

<!-- Kararın getirdiği iş, maliyet ve risk. -->
