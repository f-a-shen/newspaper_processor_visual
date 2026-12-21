# Newspaper Processor
**[by FAS](https://francisalbertshen.com)**

## Project Overall

Newspaper Processor is an experimental pipeline for transforming digitized historical newspapers into structured, searchable, and inspectable digital objects while preserving their original visual and spatial characteristics. The project treats a newspaper simultaneously as text, spatial layout, and visual evidence. Optical character recognition (OCR) provides transcription, document layout analysis identifies physical regions and preserves their spatial coordinates, and a multimodal LLM agent reconstructs the logical relationships among these regions, including article membership, reading order, and cross-page continuations.

<img src=".resource/page_001.png" alt="seattle ps layout detection" width="400">

The long-term goal is to build a system in which every reconstructed article remains traceable to the exact regions of the original scanned page. In this way, the project can support users and developers who value both "[close reading](https://guides.library.harvard.edu/literature/closereading#:~:text=Quantitative%20Social%20Science-,Close%20Reading,-About%20Close%20Reading)" through the digital exhibition of historical artifacts—-the print quality, material form, and textuality of newspapers-—and "[distant reading](https://guides.library.harvard.edu/literature/closereading#:~:text=Reading%2C%20Close%20Reading-,Distant%20Reading,-About%20Distant%20Reading)" through the convenience of a well-structured database. In the feature, projects of this kind can support work across the humanities, data science, and [knowledge-commons initiatives](https://hls.harvard.edu/library/about-the-library/library-staff/institutional-data-initiative/) by preserving the richness of historical documents while making them computationally more accessible.

