The most frequently usage for you to use this m3u8 module is perhaps you want to get the playlist URLs, here is the fast way, for example 
`def loadM3u8(m3u8url):`
    `def load_m3u8(url):`
        `urls = []`
        `m = m3u8.load(url)`
        `for seg in m.segments:`
            `urls.append(seg.absolute_uri)`
        `return urls`
    `try:`
        `videoUrls = load_m3u8(m3u8url)`
    `except Exception as e:`
        `# print('load_m3u8 {}'.format(e))`
        `return {'reason': 'load_m3u8 {}'.format(e)}  # 到此结束，不再往下执行`
    `else:`
        `return {'videoUrls': videoUrls}`
 
