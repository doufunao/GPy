# GPy

Python中的高斯过程框架

* [GPy主页](http://sheffieldml.github.io/GPy/)
* [教程笔记本](http://nbviewer.ipython.org/github/SheffieldML/notebook/blob/master/GPy/index.ipynb)
* [用户邮件列表](https://lists.shef.ac.uk/sympa/subscribe/gpy-users)
* [在线文档](https://gpy.readthedocs.org/en/latest/)
* [单元测试 (Travis-CI)](https://travis-ci.org/SheffieldML/GPy)
* [![许可证](https://img.shields.io/badge/许可证-BSD-blue.svg)](http://opensource.org/licenses/BSD-3-Clause)

#### 持续集成
|      | Travis-CI | Codecov | Readthedocs |
| ---: | :--: | :---: | :---: |
| **master:** |[![master](https://travis-ci.org/SheffieldML/GPy.svg?branch=master)](https://travis-ci.org/SheffieldML/GPy) |[![codecov.io](http://codecov.io/github/SheffieldML/GPy/coverage.svg?branch=master)](http://codecov.io/github/SheffieldML/GPy?branch=master) |[![mdocs](https://img.shields.io/badge/文档-master-blue.svg?style=flat)](http://gpy.readthedocs.org/en/master/) |
| **devel:** |[![devel](https://travis-ci.org/SheffieldML/GPy.svg?branch=devel)](https://travis-ci.org/SheffieldML/GPy) |[![codecov.io](http://codecov.io/github/SheffieldML/GPy/coverage.svg?branch=devel)](http://codecov.io/github/SheffieldML/GPy?branch=devel) |[![ddocs](https://img.shields.io/badge/文档-devel-blue.svg?style=flat)](http://gpy.readthedocs.org/en/devel/) |

### 支持平台:

[<img src="https://www.python.org/static/community_logos/python-logo-generic.svg" height="40">](https://www.python.org/) [<img src="https://upload.wikimedia.org/wikipedia/commons/5/5f/Windows_logo_-_2012.svg" height="40">](http://www.microsoft.com/en-gb/windows) [<img src="https://upload.wikimedia.org/wikipedia/commons/8/8e/OS_X-Logo.svg" height="40">](http://www.apple.com/osx/) [<img src="https://upload.wikimedia.org/wikipedia/commons/3/35/Tux.svg" height="40">](https://en.wikipedia.org/wiki/List_of_Linux_distributions)
----

Python 2.7, 3.3 及更高版本


### 引用格式

    @Misc{gpy2014,
      author =   {{The GPy authors}},
      title =    {{GPy}: Python中的高斯过程框架},
      howpublished = {\url{http://github.com/SheffieldML/GPy}},
      year = {2012--2015}
    }

### 发音:

我们喜欢将它读作 'g-pie'。

### 入门：使用pip安装

我们现在需要最新版本(0.16)的[scipy](http://www.scipy.org/)，
因此，我们强烈推荐使用[anaconda python发行版](http://continuum.io/downloads)。
使用anaconda，您可以通过以下方式安装GPy：

    conda update scipy
    pip install gpy

我们也对[enthought](http://www.enthought.com)有很好的支持，
尽管enthought目前（截至2015年9月8日）不支持scipy 0.16。

如果您想从源码安装，或想为项目做出贡献（例如通过github发送pull requests），请继续阅读。

### 安装问题排查

如果您在通过`pip install GPy`安装GPy时遇到困难，这里有一个可能的解决方案：

    git clone https://github.com/mikecroucher/GPy.git
    cd GPy
    git checkout devel
    python3 setup.py build_ext --inplace
    nosetests3 GPy/testing

### 直接下载

[![PyPI版本](https://badge.fury.io/py/GPy.svg)](https://pypi.python.org/pypi/GPy) [![源码](https://img.shields.io/badge/下载-源码-green.svg)](https://github.com/SheffieldML/GPy/releases/latest)
[![Windows](https://img.shields.io/badge/下载-Windows-orange.svg)](https://github.com/SheffieldML/GPy/releases/latest)
[![MacOSX](https://img.shields.io/badge/下载-MacOSX-blue.svg)](https://github.com/SheffieldML/GPy/releases/latest)

### Ubuntu开发者

> 注意：目前Ubuntu包索引不包含scipy 0.16.0，因此不能
> 用于GPy。我们希望这个问题能尽快解决。

在大多数情况下，开发者都在使用ubuntu。要安装所需的包：

    sudo apt-get install python-numpy python-scipy python-matplotlib

克隆此git仓库并将其添加到您的路径：

    git clone git@github.com:SheffieldML/GPy.git ~/SheffieldML
    echo 'PYTHONPATH=$PYTHONPATH:~/SheffieldML' >> ~/.bashrc


 
### OSX


我们正在努力制作预构建的发行版。
您现在可以通过[anaconda python发行版](http://continuum.io/downloads)在MacOSX上通过pip安装GPy：

    conda update scipy
    pip install gpy

如果这不起作用，那么您需要自己构建GPy，
使用[开发工具包](https://developer.apple.com/xcode/)。
下载/克隆GPy并运行构建过程：

    conda update scipy
    git clone git@github.com:SheffieldML/GPy.git ~/GPy
    cd ~/GPy
    python setup.py install

如果您不希望构建C扩展（10倍加速），
您可以运行纯python安装，只需将GPy
添加到您的python路径。

   echo 'PYTHONPATH=$PYTHONPATH:~/SheffieldML' >> ~/.profile



### 编译文档：


文档存储在doc/中，使用Sphinx Python文档生成器编译，并使用reStructuredText格式编写。

Sphinx文档可在以下位置找到：http://sphinx-doc.org/latest/contents.html


##### 安装依赖：


要编译文档，首先确保已安装Sphinx。在基于Debian的系统上，可以通过以下方式实现：

    sudo apt-get install python-pip
    sudo pip install sphinx

还需要LaTeX发行版来编译方程式。请注意，额外包是安装unicode包所必需的。要将方程式编译为HTML页面中使用的PNG格式，必须安装包*dvipng*。还需要IPython。在基于Debian的系统上，可以通过以下方式实现：

    sudo apt-get install texlive texlive-latex-extra texlive-base texlive-recommended
    sudo apt-get install dvipng
    sudo apt-get install ipython


#### 编译文档：


文档可以按如下方式编译：

    cd doc
    make html

HTML文件然后存储在doc/_build/中


## 运行单元测试：


确保通过pip安装了nose：

    pip install nose

从存储库的根目录运行nosetests：

    nosetests -v GPy/testing

或从IPython内部运行

    import GPy; GPy.tests()



## 资金支持致谢


GPy软件的当前支持来自以下项目。

* [EU FP7-HEALTH项目参考305626](http://radiant-project.eu) "RADIANT: 高通量测序数据的统计工具的快速开发和分发"

* [EU FP7-PEOPLE项目参考316861](http://staffwww.dcs.shef.ac.uk/people/N.Lawrence/projects/mlpm/) "MLPM2012: 个性化医学的机器学习"

* MRC特别培训奖学金"临床RNA-seq转录组表达的贝叶斯模型"

* [EU FP7-ICT项目参考612139](http://staffwww.dcs.shef.ac.uk/people/N.Lawrence/projects/wysiwyd/) "WYSIWYD: 你说的就是你做的"

GPy软件的先前支持来自以下项目：
* [BBSRC项目编号BB/K011197/1](http://staffwww.dcs.shef.ac.uk/people/N.Lawrence/projects/recombinant/) "使用CHO细胞基因组资源将重组基因序列与蛋白质产物可制造性联系起来"
* [EU FP7-KBBE项目参考289434](http://staffwww.dcs.shef.ac.uk/people/N.Lawrence/projects/biopredyn/) "从数据到模型：生物技术应用中数据驱动预测动态建模的新生物信息学方法和工具"
* [BBSRC项目编号BB/H018123/2](http://staffwww.dcs.shef.ac.uk/people/N.Lawrence/projects/iterative/) "计算建模和实验设计的迭代管道，用于揭示脊椎动物中的基因调控网络"
* [Erasysbio](http://staffwww.dcs.shef.ac.uk/people/N.Lawrence/projects/synergy/) "协同：通过核受体系统方法研究基因调控生物学"