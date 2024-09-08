在`websites/base.py`中提供了一个`Website`基类，类中提供了两个接口：
1. `async def get_feed_entries(self) -> list[FeedEntry]`：用于输入单个rss链接，解析得到所有item的信息，返回的list[FeedEntry]类型，其中FeedEntry定义如下：
   ```python
   @dataclass
   class FeedEntry:
       resource_title: str # 必须值，为字幕组在网站上发布的资源名，如：【喵萌奶茶屋】★07月新番★[败犬女主角也太多了！ / 败犬女主太多了！ / 负けヒロインが多すぎる！ / Make Heroine ga Oosugiru!][03][1080p][繁日双语][招募翻译时轴]
       torrent_url: str # 必须值，种子的下载链接，可以是网站的https链接，也可以是种子磁链。
       published_date: Optional[str] = None # 可选，资源发布时间
       homepage_url: Optional[str] = None # 可选，资源在网站上的主页链接，一般用于后续进一步解析得到一些资源的信息
   
       def __hash__(self):
           return hash(self.resource_title)
   ```
   基类中提供了`parse_feed`函数，可以异步调用feedparser库解析rss链接。

2. `async def extract_resource_info(
        self, entry: FeedEntry, use_extractor: bool = False
    ) -> ResourceInfo`: 用于输入FeedEntry实例，进一步解析得到资源对应的所有番剧相关资源信息，如番剧名，季度，集数等，这里得到的信息会直接用于后续的下载路径归类，资源文件重命名
   返回值`ResourceInfo`定义如下：
   ```python
   @dataclass
   class ResourceInfo:
       resource_title: str # 必须，资源名，同FeedEntry
       torrent_url: str # 必须，资源链接，同FeedEntry
   
       published_date: Optional[str] = None # 可选，资源名，同FeedEntry
       anime_name: Optional[str] = None # 番剧名，关系到下载路径的文件夹，一般是去除了季度信息之后的，如[赛马娘 第二季]应为赛马娘，否则可能刮削不到信息
       season: Optional[int] = None # 季度
       episode: Optional[int] = None # 集数
       fansub: Optional[str] = None # 字幕组名称
       quality: Optional[str] = None # 资源清晰度(分辨率)
       language: Optional[str] = None # 字幕语言
   
       def __hash__(self):
           return hash(self.resource_title)
   ```
   若用户启用了重命名功能，`use_extractor`将会传入一个True值，您可以利用Extractor返回的结果来完善您的返回值，Extractor用例如下
   ```python
   from alist_mikananirss.extractor import Extractor
   
   # 1. 解析番剧名称，获取不包含季度信息的番剧名+季度
   name_extract_result = await Extractor.analyse_anime_name(
       resource_info.anime_name
   )
   # 2. 解析资源名称
   rtitle_extract_result = await Extractor.analyse_resource_title(
       resource_info.resource_title
   )
   ```
   两者分别的返回值为：
   ```python
   @dataclass
   class ResourceTitleExtractResult:
       anime_name: str
       season: int
       episode: int
       quality: Optional[str] = None
       fansub: Optional[str] = None
       language: Optional[str] = None
   
   
   @dataclass
   class AnimeNameExtractResult:
       anime_name: str
       season: int
   ```
   但需要注意的是，Extractor返回的值也可能有误，如果您有非常确定且稳定的信息获取渠道(如蜜柑可以通过种子主页直接爬取可以获得稳定的番剧名及字幕组名)，推荐使用自己的信息。

总的来说，添加一个新的Website步骤如下：
1. 您只需要在文件夹中新建一份.py代码文件，创建您想支持的网站类，继承自Website类，覆盖实现以上两个接口函数即可，返回值的定义可以在`websites/entities.py`里找到，extractor相关实现可在`extractor`文件夹中找到。

2. 在`websites/base.py/WebsiteFactory.get_website_parser`函数内，添加您的类创建方法

3. 最后，希望能在`tests/websites`文件夹中添加您代码的单元测试，测试内容可自行决定，基本的测试应包含，1. 抄录一份RSS数据，能正确调用get_feed_entries解析，2. extract_resource_info能正确返回ResourceInfo类，且resource_title和torrent_url不能为空。

完整的实现示例可见`websites/mikan.py`