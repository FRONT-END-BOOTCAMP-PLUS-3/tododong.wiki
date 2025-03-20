동영상 목록이나 게시물 목록처럼 무한 스크롤이 필요한 경우, 일정 부분만 먼저 불러오고 사용자가 스크롤할 때 추가 데이터를 로드하는 방식이 효율적이다. 이를 구현하는 방법 중 하나로 `IntersectionObserver` API가 있다.

<br />

## IntersectionObserver란?

`IntersectionObserver`는 특정 요소가 화면에 보이는지를 감지하는 웹 API. 이를 활용하면 이벤트 리스너 없이 스크롤을 감지 할 수 있다.

### 주요 기능

- 특정 요소가 뷰포트에 들어오는지 감지
- 요소가 보이는 비율(visibility ratio) 설정 가능

<br />

## Youtube 동영상 리스트 무한 스크롤 구현

1. Youtube 동영상 fetch 함수
    
    ```tsx
    const fetchYouTubeVideos = async (
      query: string,
      nextPageToken: string | null = null
    ) => {
      try {
        //  비디오 데이터
        const videoRes = await fetch(
          `${process.env.NEXT_PUBLIC_YOUTUBE_SEARCH_URL}?part=snippet&q=${encodeURIComponent(query)}&type=video&maxResults=16&key=${process.env.NEXT_PUBLIC_YOUTUBE_API_KEY}${nextPageToken ? `&pageToken=${nextPageToken}` : ''}`
        );
    
        if (!videoRes.ok) throw new Error('YouTube API 호출 실패');
    
        const videoData = await videoRes.json();
        const videos: Video[] = videoData.items;
    
        return {
          videos,
          nextPageToken: videoData.nextPageToken,
        };
      } catch (error) {
        console.error('Error fetching YouTube:', error);
        return { videos: [], nextPageToken: null };
      }
    };
    ```
    

1. 스크롤 감지 함수
    
    ```tsx
    const observer = useCallback(
      (node: HTMLDivElement) => {
        if (isLoading) return;
        if (node) {
          const options = {
            root: null, // 뷰포트를 기준으로 감지
            rootMargin: '20px', // 여유 공간
            threshold: 1.0, // 요소가 100% 보일 때 실행
          };
          const observer = new IntersectionObserver(([entry]) => {
            if (entry.isIntersecting) {
              getMoreVideos();
            }
          }, options);
          observer.observe(node);
        }
      },
      [isLoading, getMoreVideos]
    );
    ```
    

1. 추가 동영상 fetch 함수
    
    ```tsx
    const getMoreVideos = useCallback(async () => {
      if (isLoading || !nextPageToken) return;
    
      setIsLoading(true);
      const { videos: newVideos, nextPageToken: newToken } =
        await fetchYouTubeVideos(query, nextPageToken);
    
      // 중복 동영상 필터링
      setVideos((prevVideos) => {
        const existingVideoIds = new Set(
          prevVideos.map((video) => video.id.videoId)
        );
        const filteredNewVideos = newVideos.filter(
          (video) => !existingVideoIds.has(video.id.videoId)
        );
    
        return [...prevVideos, ...filteredNewVideos];
      });
    
      setNextPageToken(newToken);
      setIsLoading(false);
    }, [isLoading, nextPageToken, query]);
    ```