# Contexte ?


![kari](images/kari.png)<!-- .element: height="400" -->

## Un besoin métier


![reference_manual](images/reference_manual.png)<!-- .element: height="400" style="box-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)" -->
## 🎁


> Client systems must comply with the standards **IEC&nbsp;61400-25** and **IEC&nbsp;61850-8-1**.
# 🤔


![search_iec](images/search_iec.png)<!-- .element: height="500" -->


![mz-automation-github](images/mz-automation-github.png)<!-- .element: height="400" -->

[github](https://github.com/mz-automation/libiec61850)



# Ruby-FFI

> Ruby-FFI is a gem for programmatically loading dynamically-linked native libraries, binding functions within them, and calling those functions from Ruby code.


```ruby[|4|6|8|]
require "ffi"

module Iec61850
  extend FFI::Library

  ffi_lib File.expand_path("./libiec61850.so")

  attach_function :IedConnection_create, [], :pointer
end
```

```ruby[3]
class IecClient
  def initialize
    @connection = Iec61850::IedConnection_create
  end
end
```
<!-- .element: class="fragment" -->


![those who know](images/those_who_know.png)<!-- .element: height="500" -->


<div style="display: flex; justify-content: center; gap: 1rem">
  <img src="images/lib_a.png" height="500" style="box-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)" >
  <img src="images/lib_b.png" height="500" style="box-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)" >
</div>


<video autoplay loop src="images/client.mp4" height="500" style="box-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)" ></video>


![fire](images/c_rails_fire.png)<!-- .element: height="300" -->



# Défis


Besoin de build la lib pour la machine de production.


```bash
#!/bin/bash

git clone https://github.com/mz-automation/libiec61850.git
cd libiec61850
mkdir build && cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/libiec61850
make -j$(nproc)
make install
export LD_LIBRARY_PATH=$HOME/libiec61850/lib64:$LD_LIBRARY_PATH
export CPATH=$HOME/libiec61850/include:$CPATH
```

```diff
module Iec61850
  extend FFI::Library

- ffi_lib File.expand_path("./libiec61850.so")
+ subpath = Rails.env.local? ? "lib" : "lib64"
+ ffi_lib File.expand_path("~/libiec61850/#{subpath}/libiec61850.so")
```
<!-- .element: class="fragment" -->


Gestion de la mémoire.

```bash
[BUG] Segmentation fault at 0x0000000000000000
ruby 3.3.4 (2024-07-09 revision be1089c8ec) +YJIT [x86_64-linux]

-- Control frame information -----------------------------------------------
c:0035 p:---- s:0215 e:000214 CFUNC  :IedConnection_destroy
```


### etc.

- Protocole d'authentification
- Serveur accessible uniquement depuis la machine de production (VPN)


### le meilleur pour la fin
![email](images/email.png)<!-- .element: height="400" -->




🖐️ ❓️
