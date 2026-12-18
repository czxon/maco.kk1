(async () => {
  const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
  const headers = {
    "x-ig-app-id": "936619743392459",
    "x-requested-with": "XMLHttpRequest",
  };

  const get = async (url) => {
    const res = await fetch(url, { headers, credentials: "include" });
    if (res.status === 429) throw new Error("โดนจำกัดการเรียก (429) รอ 15-30 นาทีแล้วรันใหม่");
    if (!res.ok) throw new Error("เรียกข้อมูลไม่สำเร็จ: " + res.status);
    return res.json();
  };

  // ดึงไอดีบัญชีที่ล็อกอินอยู่จาก cookie
  const userId = (document.cookie.match(/ds_user_id=(\d+)/) || [])[1];
  if (!userId) {
    console.error("ไม่พบ ds_user_id: กรุณาล็อกอิน instagram.com ในแท็บนี้ก่อน");
    return;
  }
  console.log("ไอดีบัญชี:", userId);

  const fetchAll = async (type) => {
    const list = [];
    let maxId = "";
    do {
      const d = await get(
        `https://www.instagram.com/api/v1/friendships/${userId}/${type}/?count=100` +
          (maxId ? `&max_id=${maxId}` : "")
      );
      list.push(...d.users.map((u) => u.username));
      maxId = d.next_max_id || "";
      console.log(`${type}: ดึงแล้ว ${list.length} คน...`);
      await sleep(1500 + Math.random() * 1500);
    } while (maxId);
    return list;
  };

  const followers = await fetchAll("followers");
  const following = await fetchAll("following");

  const followerSet = new Set(followers);
  const notFollowBack = following.filter((u) => !followerSet.has(u));

  console.log(`%cผู้ติดตาม: ${followers.length} | กำลังติดตาม: ${following.length}`, "font-weight:bold");
  console.log(`%cคนที่ไม่ฟอลกลับ (${notFollowBack.length} คน):`, "color:orange;font-weight:bold");
  console.table(notFollowBack.map((u) => ({ username: u, link: `https://instagram.com/${u}` })));

  const KEY = "ig_followers_" + userId;
  const prev = JSON.parse(localStorage.getItem(KEY) || "null");
  if (prev) {
    const unfollowedMe = prev.filter((u) => !followerSet.has(u));
    const newFollowers = followers.filter((u) => !prev.includes(u));
    console.log(`%cคนที่เลิกติดตามเรา (${unfollowedMe.length} คน):`, "color:red;font-weight:bold");
    console.table(unfollowedMe.map((u) => ({ username: u, link: `https://instagram.com/${u}` })));
    console.log(`%cคนที่เพิ่งมาติดตามใหม่ (${newFollowers.length} คน):`, "color:green;font-weight:bold");
    console.table(newFollowers);
  } else {
    console.log("รันครั้งแรก: บันทึกรายชื่อไว้แล้ว รอบหน้าจะบอกได้ว่าใครเลิกติดตาม");
  }
  localStorage.setItem(KEY, JSON.stringify(followers));
})();
