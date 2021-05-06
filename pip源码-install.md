# pip__main__.py
## pick
main,_internal-cli-main.py

![](/uploads/blog/202009/attach_1636ca13204dfb61.png)
main,base_command.py
![](/uploads/blog/202009/attach_1636ca28afe3e85d.png)
__main,base_command.py
![](/uploads/blog/202009/attach_1636ca3f066775ae.png)
wrapper,req_command.py
![](/uploads/blog/202009/attach_1636ca4e2cbf9ab4.png)
run,install.py
![](/uploads/blog/202009/attach_1636ca5418f3ef58.png)
resolve,resolution\legacy\resolver.py
![](/uploads/blog/202009/attach_1636cab2ff062270.png)
_resolve_one,resolver.py
![](/uploads/blog/202009/attach_1636cac71aff507f.png)
_get_dist_for,resolver.py
![](/uploads/blog/202009/attach_1636caefc8b0c044.png)
_populate_link,resolver.py
![](/uploads/blog/202009/attach_1636cb153135c94e.png)
_find_requirement_link,resolver.py
![](/uploads/blog/202009/attach_1636cb3e6640f4ca.png)
find_requirement,package_finder.py
![](/uploads/blog/202009/attach_1636cb55141fd5b7.png)
find_best_candidate，package_finder.py
![](/uploads/blog/202009/attach_1636cb6849638558.png)
find_all_candidates，package_finder.py
![](/uploads/blog/202009/attach_1636cb748e470e39.png)
get_applicable_candidates, package_finder.py
![](/uploads/blog/202009/attach_1636cc4ee58edf63.png)
sort_best_candidate，package_finder.py
![](/uploads/blog/202009/attach_1636cca04585b485.png)
_sort_key，package_finder.py
![](/uploads/blog/202009/attach_1636ccb2efb5d1ef.png)

_sort_key, package_finder.py:519
sort_best_candidate, package_finder.py:559
get_applicable_candidates, package_finder.py:480
compute_best_candidate, package_finder.py:570
evaluate_link, package_finder.py:164
get_install_candidate, package_finder.py:758
evaluate_links, package_finder.py:779
process_project_url, package_finder.py:799返回满足要求软件包
find_all_candidates, package_finder.py:826根据项目与软件包名寻找
find_best_candidate, package_finder.py:881
find_requirement, package_finder.py:899
_find_requirement_link, resolver.py:269
_populate_link, resolver.py:304
_get_dist_for, resolver.py:338
_resolve_one, resolver.py:387
resolve, resolver.py:182
run, install.py:324
wrapper, req_command.py:181
_main, base_command.py:228
main, base_command.py:121
main, main.py:75
<module>, __main__.py:26

## 解析依赖
prepare_linked_requirement，preparer.py
![](/uploads/blog/202009/attach_16371108eab5e2cd.png)
_log_preparing_link，preparer.py
![](/uploads/blog/202009/attach_163717b70d98982c.png)
## conflicts
校验软件包是否冲突
![](/uploads/blog/202009/attach_1634e7ad92fe8334.png)

确认冲突
![](/uploads/blog/202009/attach_1634e7c076b0713e.png)
校验
![](/uploads/blog/202009/attach_1634e7e4ae3cd737.png)
从待安装包中获取软件包集
![](/uploads/blog/202009/attach_1634e98452a39741.png)
获取软件包信息
![](/uploads/blog/202009/attach_1634e844c534483f.png)
创建白名单
![](/uploads/blog/202009/attach_1634e87287d322b8.png)
校验包集
![](/uploads/blog/202009/attach_1634e95bd8433089.png)

# 结构图：
![](/uploads/blog/202009/attach_1634ea56622ca676.png)


