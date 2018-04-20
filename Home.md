
**# # # # # # # # # # # # # # # # # # # 获取器 过滤器 代理队列，（API） 定时检测器**
***

# html = """
# <html><head><title>The Dormouse's story</ti****tle></head>
# <body>
# <p class="title" name="dromouse"><b>The Dormouse's story</b></p>
# <p class="story">Once upon a time there were three little sisters; and their names were
# <a href="http://example.com/elsie" class="sister" id="link1"><!-- Elsie --></a>,
# <a href="http://example.com/lacie" class="sister" id="link2">Lacie</a> and
# <a href="http://example.com/tillie" class="sister" id="link3">Tillie</a>;
# and they lived at the bottom of a well.</p>
# <p class="story">...</p>
# """

1. # from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.prettify())*
# print(soup.title.string)
# prettify 格式化代码
# .title 打印title


1. # 选择元素(标签选择器)
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.title)
# print(type(soup.title))  # 返回的是一种tag类型
# print(soup.head)
# print(soup.p)# 标签选择器，在选取p的时候选取的是第一个

1. # 获取名称
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.title.name)

1. # 获取属性
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.p.attrs['name'])
# print(soup.p['name'])

1. # 获取内容
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.p.string)

# 嵌套选择
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.head.title.string)

# 子节点和子孙节点
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.p.contents)# 获取的类型是list

# from bs4 import BeautifulSoup
# soup = BeautifulSoup (html, 'lxml')
# print(soup.p.children)
# for i,child in enumerate(soup.p.children):
#     print(i,child)
# 实际上是一个迭代器，不i是一个实在列表，循环的方式才取到数据

# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.p.descendants)# 子孙节点
# for i, child in enumerate(soup.p.descendants):
#     print(i, child)

# 父节点和祖先节点
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.a.parent)

# 兄弟节点
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(list(enumerate(soup.a.next_siblings)))
# print(list(enumerate(soup.a.previous_siblings)))

# 标准选择器
# find_all(name,attrs,recursive,text,**kwargs)
html='''
<div class="panel">
    <div class="panel-heading">
        <h4>Hello</h4>
    </div>
    <div class="panel-body">
        <ul class="list" id="list-1">
            <li class="element">Foo</li>
            <li class="element">Bar</li>
            <li class="element">Jay</li>
        </ul>
        <ul class="list list-small" id="list-2">
            <li class="element">Foo</li>
            <li class="element">Bar</li>
        </ul>
    </div>
</div>
'''
# name
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.find_all('ul'))
# print(type(soup.find_all('ul')[0]))

# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# for ul in soup.find_all('ul'):
#     print(ul.find_all('li'))

# attrs
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(list(enumerate(soup.a.parents)))

# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.find_all(attrs={'id': 'list-1'}))
# print(soup.find_all(attrs={'name': 'elements'}))

# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.find_all(id='list-1'))
# print(soup.find_all(class_='element'))

# text
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.find_all(text='Foo'))

#find( name , attrs , recursive , text , **kwargs )
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.find('ul'))
# print(type(soup.find('ul')))
# print(soup.find('page'))

# CSS选择器
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# print(soup.select('.panel .panel-heading'))
# print(soup.select('ul li'))
# print(soup.select('#list-2 .element'))
# print(type(soup.select('ul')[0]))

# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# for ul in soup.select('ul'):
#     print(ul.select('li'))

# 获取属性
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# for ul in soup.select('ul'):
#     print(ul['id'])
#     print(ul.attrs['id'])

# 获取内容
# from bs4 import BeautifulSoup
# soup = BeautifulSoup(html, 'lxml')
# for li in soup.select('li'):
#     print(li.get_text())