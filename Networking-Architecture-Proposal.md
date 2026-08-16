LLM 코루틴:      LLM 요청 -> await -> 처리(1) -> Naver 요청 -> await...
Discord 코루틴:  3초 대기 -> await -> 반응 처리 -> ...


auto http_request(HttpRequest request); 가 존재해서 ..
auto rep = co_await http.http_request(...); 형태로 하는거 어떰?
if(rep.type == buy){

auto rep = co_await discord.허가(buy_msg);
if(rep.ok){

auto rep = co_await http.request(....);
}
}
class Discord {
auto send(..){
rb.push();
}
std::mutex?
ring_buffer rb;
}

이러면 LLM과 LLM이 요청하는 사항을 Task<void> llm_task() 코루틴에서 처리하는게 가능함.
어차피 LLM이 대답을 해줘야 다음 작업으로 넘아가고, 반대로 API응답이 돌아와야 LLM한테 답할 메시지가 생기는 형태여서 이게 좋은듯.

---
discord의 경우 llm_task에서 co_await discord_request(...) 하면 됨.  이러면
--- 
