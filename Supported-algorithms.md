### Classic text compression algorithms

* **lz77** -- the classic lossless data compression algorithm published by A. Lempel and J. Ziv. Links: [paper](http://dx.doi.org/10.1109/TIT.1977.1055714), [wikipedia](http://en.wikipedia.org/wiki/LZ77_and_LZ78).
* **lzInf** -- the same algorithm as **lz77** with infinite scanning window.
* **lzw** -- the classic lossless data compression algorithm published by A. Lempel and J. Ziv and improved by T. Welch. Links: [paper](http://dx.doi.org/10.1109%2FMC.1984.1659158), [wikipedia](http://en.wikipedia.org/wiki/Lempel%E2%80%93Ziv%E2%80%93Welch).

### Text to straight-line programm algortihms

* **avlSlp** -- the almost linear time grammar-based compression algorithm using AVL trees published by W. Rytter and improved by I. Burmistrov and L. Khvorost. Links: [W. Rytter paper](http://dx.doi.org/10.1016/S0304-3975(02)00777-6), [I. Burmistrov, L. Khvorost paper](http://dx.doi.org/10.1109/CCP.2011.8)
* **avlSlpConcurrent** -- the multithreaded version of **avlSlp**
* **cartesianSlp** -- the almost linear time grammar-based compression algorithm using Cartesian trees published by I. Burmistrov, A. Kozlova, E. Kurpilyansky, L. Khvorost. Links: [paper](http://link.springer.com/article/10.1007%2Fs10958-013-1394-6).
* **lcaOnlineSlp** -- the simple and efficient online algorithm for grammar-based compression published by S. Maruyama, H. Sakamoto, M. Takeda. Links: [paper](http://dx.doi.org/10.3390/a5020214).

The project contains implementations of pattern matching alogrithm for texts (Knuth-Morris-Pratt, [wikipedia](https://en.wikipedia.org/wiki/Knuth%E2%80%93Morris%E2%80%93Pratt_algorithm)) and for SLPs (Y. Lifshits, [paper](http://dx.doi.org/10.1007/978-3-540-73437-6_24)) but they aren't available at API. If you need them to test then write a letter to me.