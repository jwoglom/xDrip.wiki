Current update steps:

```bash
git co master
git ren master-2021XXXX

git nbupstream master
git co master

git pull -r origin aaa-donotmerge-fork

# g6sensorchange (https://github.com/NightscoutFoundation/xDrip/pull/1751)
git cherry-pick e9862ad43a8b627da99b2db94ea82b3d5ad818b1
git cherry-pick d8217abe4618b24be8add39cf2075e53c11ac91c

# ns-upload-battery (https://github.com/NightscoutFoundation/xDrip/pull/1709)
git cherry-pick 5970659efc9cad3e8881f9e4928e64f7550b70cb
git cherry-pick d2169087a20a3b2cc2f16d385812819dbd810a8b
git cherry-pick 92956f73f49dc199e2539ba055ec0d647876b91e
git cherry-pick 7e7706f2ed6f9eb6c1ef55d2605562cef4316fb9

# high-predictions (https://github.com/NightscoutFoundation/xDrip/pull/441)
git cherry-pick 98c97f0980731f0431b41a9e8a2198717067591e # requires manual change
git cherry-pick 5f40669e9fffc092ba1c333ec6d52adc2845b97a
# skip merge commit 70b57403ab0f5fcfe70d97a942a0e75ca0f3be7cSKIP
git cherry-pick 7138b05549602372fffcdf9cbcf11d8b4653db0a # may be empty
git cherry-pick 24ad2e8a1a711a205dd52e4b9b9a3bdd0545580e
git cherry-pick 24f260a1c92792374b20e9719c86f20950e76edb
```