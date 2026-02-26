## 1. Clean Summary Across All URLs

|Status Code|Meaning|Total Requests|Explanation|
|---|---|---|---|
|**200**|✅ OK|136|File downloaded completely (normal successful downloads)|
|**206**|⚙️ Partial Content|56,306|File was split into many chunks — browsers or download managers fetching in parts|
|**0**|⚠️ Incomplete|6|Requests didn’t finish or were canceled before completing|
|**502**|🚨 Bad Gateway|1|CDN couldn’t connect to Sanity’s origin for that request (rare error)|

**Summary:**  
Out of tens of thousands of total requests, the vast majority (99%+) are 206 partial requests, which are not multiple users — just many small chunked transfers for a few large `.zip` files. This explains the inflated bandwidth reports (~6 GB+ per day) without an equal number of real user downloads.

---

## 2. Per-File Breakdown

### File: `04d40bbc1d8b215d83607eb26ffac93c6e820a74.zip`

- ✅ 200 (OK): 2 complete downloads
    
- ⚠️ 0 (Incomplete): 1 interrupted attempt
    

### File: `059e388ca1eb027f2b69aa2d4b8f1bcdc6263105.zip`

- ✅ 200 (OK): 22 full downloads
    
- ⚙️ 206 (Partial): 6,513 chunked requests
    
- ⚠️ 0 (Incomplete): 3 aborted attempts
    

### File: `0fe76946c77ae59c07327a28a1a79d0cf9b18bbc.zip`

- ✅ 200 (OK): 29 complete downloads
    
- ⚙️ 206 (Partial): 44,463 chunked requests
    

### File: `57d43ceeae82bb593e4d0b1b7da3a44666414f81.zip`

- ✅ 200 (OK): 44 full downloads
    
- ⚙️ 206 (Partial): 9,002 chunked requests
    

### File: `69bcfed6caa64918db9147cbc526534e2806bfee.zip`

- ✅ 200 (OK): 7 complete downloads
    
- ⚙️ 206 (Partial): 336 partial chunk requests
    

### File: `738e442feac63e67e3d5671b0b673a4a8d691b61.zip`

- ✅ 200 (OK): 10 complete downloads
    
- ⚙️ 206 (Partial): 1,436 chunked requests
    

### File: `5491d03c93e0f8b9a3b99f8cebabb30ddc09e501.zip`

- ✅ 200 (OK): 9 complete downloads
    
- ⚙️ 206 (Partial): 923 chunked requests
    

### File: `a6f682cc79b0512dea5facca871c18c2ca64fa87.zip`

- ✅ 200 (OK): 3 full downloads
    
- ⚙️ 206 (Partial): 74 chunked requests
    

### File: `f2a2b281f5430fb09e0f6768a1c27b64a25eb5fc.zip`

- ✅ 200 (OK): 6 full downloads
    
- ⚙️ 206 (Partial): 11 chunked requests
    

### Miscellaneous smaller `.zip` files

- 1–2 full downloads each
    
- Minimal or no 206 partial requests
    
- One file triggered a single **502 Bad Gateway**
    

---

## 3. Notes & Recommendations

1. Real downloads are the 200 responses (≈136 total).
    
2. Bandwidth spike is caused by thousands of 206 partial requests for large `.zip` files.
    
3. There is no evidence of malicious activity.
    
4. Next steps to improve efficiency and reduce bandwidth:
    
    - Reduce `.zip` file sizes.
        
    - Adjust CDN caching or implement `Cache-Control: no-store` for downloads.
        
    - Consider server-side streaming of large files to bypass chunked requests entirely.
        

---

_Prepared for client review._