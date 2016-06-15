This page collects relevant academic resources related to computational **optimal transport**
and its applications in computer science and statistics. It has been focused on more recent
state-of-the-art literature since 2010. We are trying to gather literature
work from different communities and hopefully reach consensus accordingly. 

This page was originally created by Jianbo Ye. Please feel free to add new papers.

## Preprints
Kolouri, Soheil, Yang Zou, and Gustavo K. Rohde. "Sliced Wasserstein Kernels for Probability Distributions." arXiv preprint arXiv:1511.03198 (2015). [pdf](http://arxiv.org/abs/1511.03198)

Ye, Jianbo, Panruo Wu, James Z. Wang and Jia Li. "Accelerated Discrete Distribution Clustering under Wasserstein Distance." arXiv preprint arXiv:1510.00012 (2015). [pdf](http://arxiv.org/abs/1510.00012)

Chizat, Lenaic, et al. "Unbalanced optimal transport: geometry and Kantorovich formulation." arXiv preprint arXiv:1508.05216 (2015). [pdf](http://arxiv.org/abs/1508.05216)

Chizat, Lenaic, et al. "An Interpolating Distance between Optimal Transport and Fischer-Rao." arXiv preprint arXiv:1506.06430 (2015). [pdf](http://arxiv.org/abs/1506.06430)

Kondratyev, Stanislav, Léonard Monsaingeon, and Dmitry Vorotnikov. "A new optimal transport distance on the space of finite Radon measures." arXiv preprint arXiv:1505.07746 (2015). [pdf](http://arxiv.org/abs/1505.07746)

Ramdas, Aaditya, Nicolas Garcia, and Marco Cuturi. "On Wasserstein Two Sample Testing and Related Families of Nonparametric Tests." arXiv preprint arXiv:1509.02237 (2015). [pdf](http://arxiv.org/abs/1509.02237)

Anderes, Ethan, Steffen Borgwardt, and Jacob Miller. "Discrete Wasserstein Barycenters: Optimal Transport for Discrete Data." arXiv preprint arXiv:1507.07218 (2015). [pdf](http://arxiv.org/abs/1507.07218)

Rippl, Thomas, Axel Munk, and Anja Sturm. "Limit laws of the empirical Wasserstein distance: Gaussian distributions." arXiv preprint arXiv:1507.04090 (2015). [pdf](http://arxiv.org/abs/1507.04090)

Montavon, Grégoire, Klaus-Robert Müller, and Marco Cuturi. "Wasserstein Training of Boltzmann Machines." arXiv preprint arXiv:1507.01972 (2015). [pdf](http://arxiv.org/abs/1507.01972)

Carlier, Guillaume, Adam Oberman, and Edouard Oudet. "Numerical methods for matching for teams and Wasserstein barycenters." arXiv preprint arXiv:1411.3602 (2014). [pdf](http://arxiv.org/pdf/1411.3602.pdf)

Cuturi, Marco, Gabriel Peyré, and Antoine Rolet. "A smoothed dual approach for variational wasserstein problems." arXiv preprint arXiv:1503.02533 (2015). [pdf](http://arxiv.org/pdf/1503.02533.pdf)

Gu, Xianfeng, et al. "Variational principles for Minkowski type problems, discrete optimal transport, and discrete Monge-Ampere equations." arXiv preprint arXiv:1302.5472 (2013). [pdf](http://arxiv.org/pdf/1302.5472)

## Basic Theory and Computational Method

### Theory

Villani, Cédric. Topics in optimal transportation. No. 58. American Mathematical Soc., 2003.

Villani, Cédric. Optimal transport: old and new. Vol. 338. Springer Science & Business Media, 2008.

Brenier, Yann. "Polar factorization and monotone rearrangement of vector‐valued functions." Communications on pure and applied mathematics 44.4 (1991): 375-417. [pdf](http://www.math.toronto.edu/~mccann/assignments/477/Brenier91.pdf)

Benamou, Jean-David, and Yann Brenier. "A computational fluid mechanics solution to the Monge-Kantorovich mass transfer problem." Numerische Mathematik 84.3 (2000): 375-393. [pdf](http://www.springerlink.com/index/40PGJBKDC9V0UH94.pdf)

McCann, Robert J. "A convexity principle for interacting gases." Advances in mathematics 128.1 (1997): 153-179. [pdf](http://www.sciencedirect.com/science/article/pii/S0001870897916340)

Nguyen, XuanLong. "Convergence of latent mixing measures in finite and infinite mixture models." The Annals of Statistics 41.1 (2013): 370-400. [pdf](http://projecteuclid.org/euclid.aos/1364302747)

Canas, Guillermo, and Lorenzo Rosasco. "Learning probability measures with respect to optimal transport metrics." Advances in Neural Information Processing Systems. 2012. [pdf](http://papers.nips.cc/paper/4651-learning-probability-measures-with-respect-to-optimal-transport-metrics)

Andoni, Alexandr, et al. "Efficient sketches for earth-mover distance, with applications." 2009 50th Annual IEEE Symposium on Foundations of Computer Science. IEEE, 2009. [pdf](http://www.computer.org/csdl/proceedings/focs/2009/3850/00/3850a324-abs.html)

Naor, Assaf, and Gideon Schechtman. "Planar Earthmover is not in L_1." SIAM Journal on Computing 37.3 (2007): 804-826. [pdf](http://epubs.siam.org/doi/pdf/10.1137/05064206X)

### Fast Computation and Nearest Neighbor Search

**Combinatorial Method**

Tang, Yu, et al. "Earth mover's distance based similarity search at scale." Proceedings of the VLDB Endowment 7.4 (2013): 313-324. [pdf](http://dl.acm.org/citation.cfm?id=2732249)

Pele, Ofir, and Michael Werman. "Fast and robust earth mover's distances." Computer vision, 2009 IEEE 12th international conference on. IEEE, 2009. [pdf](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=5459199)

Rubner, Yossi, Carlo Tomasi, and Leonidas J. Guibas. "A metric for distributions with applications to image databases." Computer Vision, 1998. Sixth International Conference on. IEEE, 1998. [project page](http://robotics.stanford.edu/~rubner/emd/default.htm)

**Numerical Method**

Wang, Huahua, and Arindam Banerjee. "Bregman alternating direction method of multipliers." Advances in Neural Information Processing Systems. 2014. [pdf](http://papers.nips.cc/paper/5612-making-pairwise-binary-graphical-models-attractive)

Solomon, Justin, et al. "Earth mover's distances on discrete surfaces." ACM Transactions on Graphics (TOG) 33.4 (2014): 67. [pdf](http://dl.acm.org/citation.cfm?id=2601175)

Cuturi, Marco. "Sinkhorn distances: Lightspeed computation of optimal transport." Advances in Neural Information Processing Systems. 2013. [pdf](http://papers.nips.cc/paper/4927-sinkhorn-distances-lightspeed-computation-of-optimal-transport)

Ling, Haibin, and Kazunori Okada. "An efficient earth mover's distance algorithm for robust histogram comparison." Pattern Analysis and Machine Intelligence, IEEE Transactions on 29.5 (2007): 840-853. [pdf](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=4135678)

### Wasserstein Barycenter, Clustering and PCA

Seguy, Vivien, and Marco Cuturi. "An Algorithmic Approach to Compute Principal Geodesics in the Wasserstein Space." NIPS (2015). [pdf](http://arxiv.org/abs/1506.07944)

Bigot, Jérémie, et al. "Geodesic PCA in the Wasserstein space." arXiv preprint arXiv:1307.7721 (2013).

Boissard, Emmanuel, Thibaut Le Gouic, and Jean-Michel Loubes. "Distribution’s template estimate with Wasserstein metrics." Bernoulli 21.2 (2015): 740-759.

Wang, Wei, et al. "A linear optimal transportation framework for quantifying and visualizing variations in sets of images." International journal of computer vision 101.2 (2013): 254-269.

Benamou, Jean-David, et al. "Iterative bregman projections for regularized transportation problems." SIAM Journal on Scientific Computing 37.2 (2015): A1111-A1138. [pdf](http://epubs.siam.org/doi/abs/10.1137/141000439)


Cuturi, Marco, and Arnaud Doucet. "Fast Computation of Wasserstein Barycenters." Proceedings of the 31st International Conference on Machine Learning (ICML-14). 2014. [pdf](http://jmlr.org/proceedings/papers/v32/cuturi14.pdf)

Agueh, Martial, and Guillaume Carlier. "Barycenters in the Wasserstein space." SIAM Journal on Mathematical Analysis 43.2 (2011): 904-924. [pdf](http://epubs.siam.org/doi/abs/10.1137/100805741)

Galichon, Alfred, and Bernard Salanié. "Matching with trade-offs: Revealed preferences over competing characteristics." (2010). [pdf](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.407.9152&rep=rep1&type=pdf)





## Applications 


### Computer Vision

*Due to the large body of literature on the computer vision application of Earth Mover's Distance, we are not able to cover all of them*

Li, Jia, and James Z. Wang. "Real-time computerized annotation of pictures." Pattern Analysis and Machine Intelligence, IEEE Transactions on 30.6 (2008): 985-1002. [pdf](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=4420087)

Grauman, Kristen, and Trevor Darrell. "Fast contour matching using approximate earth mover's distance." Computer Vision and Pattern Recognition, 2004. CVPR 2004. Proceedings of the 2004 IEEE Computer Society Conference on. Vol. 1. IEEE, 2004. [pdf](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=1315035)

Rubner, Yossi, Carlo Tomasi, and Leonidas J. Guibas. "The earth mover's distance as a metric for image retrieval." International journal of computer vision 40.2 (2000): 99-121. [pdf](http://link.springer.com/article/10.1023/A:1026543900054)

### Natural Language Processing

Matt J. Kusner, Yu Sun, Nicholas I. Kolkin , Kilian Q. Weinberger. "From Word Embeddings to Document Distances" International Conference on Machine Learning (ICML), 2015 Lille, France. [pdf](http://www.cs.cornell.edu/~kilian/papers/wmd_metric.pdf)

Wan, Xiaojun. "A novel document similarity measure based on earth mover’s distance." Information Sciences 177.18 (2007): 3718-3730. [pdf](http://www.sciencedirect.com/science/article/pii/S0020025507001363)

### Computer Graphics and Imaging Science

Zhengyu Su, Yalin Wang, Rui Shi, Wei Zeng, Jian Sun, Feng Luo, Xianfeng Gu, "Optimal Mass Transport for Shape Matching and Comparison." IEEE Trans. Pattern Anal. Mach. Intell. 37(11): 2246-2259 (2015) [pdf](http://ieeexplore.ieee.org/xpl/login.jsp?tp=&arnumber=7053911)

Gramfort, Alexandre, Gabriel Peyré, and Marco Cuturi. "Fast Optimal Transport Averaging of Neuroimaging Data." Information Processing in Medical Imaging (IPMI). Springer, 2015. [pdf](https://hal.archives-ouvertes.fr/hal-01135198/)

Solomon, Justin, et al. "Convolutional Wasserstein Distances: Efficient Optimal Transportation on Geometric Domains." ACM Transactions on Graphics (Proc. SIGGRAPH 2015), to appear (2015). [pdf](http://www.iip.ist.i.kyoto-u.ac.jp/member/cuturi/Papers/convolutional_w2.compressed_SIGGRAPH.pdf)

Rabin, Julien, et al. "Wasserstein barycenter and its application to texture mixing." Scale Space and Variational Methods in Computer Vision. Springer Berlin Heidelberg, 2012. 435-446. [pdf](http://link.springer.com/chapter/10.1007/978-3-642-24785-9_37)

de Goes, Fernando, et al. "Blue noise through optimal transport." ACM Transactions on Graphics (TOG) 31.6 (2012): 171. [pdf](http://dl.acm.org/citation.cfm?id=2366190)

Bonneel, Nicolas, et al. "Displacement interpolation using lagrangian mass transport." ACM Transactions on Graphics (TOG). Vol. 30. No. 6. ACM, 2011. [pdf](http://dl.acm.org/citation.cfm?id=2024192)

Dominitz, Ayelet, and Allen Tannenbaum. "Texture mapping via optimal mass transport." Visualization and Computer Graphics, IEEE Transactions on 16.3 (2010): 419-433. [pdf](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=5072214)

ur Rehman, Tauseef, et al. "3D nonrigid registration via optimal mass transport on the GPU." Medical image analysis 13.6 (2009): 931-940. [pdf](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2811327/)

## Machine Learning

Peyré, Gabriel, Marco Cuturi, and Justin Solomon. "Gromov-Wasserstein Averaging of Kernel and Distance Matrices." ICML 2016. 2016. [pdf](http://jmlr.org/proceedings/papers/v48/peyre16.pdf)


Shafieezadeh Abadeh, Soroosh, Peyman Mohajerin Esfahani, and Daniel Kuhn. "Distributionally Robust Logistic Regression." NIPS (2015) [pdf](http://arxiv.org/abs/1509.09259)

Frogner, Charlie, et al. "Learning with a Wasserstein Loss." NIPS (2015). [pdf](http://arxiv.org/abs/1506.05439)

Srivastava, Sanvesh, et al. "WASP: Scalable Bayes via barycenters of subset posteriors." Proceedings of the Eighteenth International Conference on Artificial Intelligence and Statistics. 2015. [pdf](https://stat.duke.edu/sites/default/files/papers/2014-05.pdf)


Cuturi, Marco, and David Avis. "Ground metric learning." The Journal of Machine Learning Research 15.1 (2014): 533-564. [pdf](http://dl.acm.org/citation.cfm?id=2627452)

Zhou, Ding, Jia Li, and Hongyuan Zha. "A new mallows distance based metric for comparing clusterings." Proceedings of the 22nd international conference on Machine learning. ACM, 2005. [pdf](http://dl.acm.org/citation.cfm?id=1102481)