# Sheet: Common mistakes

  ------------------------------------------------------------------------------------------------
  Unnamed: 0      Common mistake cần tránh              Unnamed: 2
  --------------- ------------------------------------- ------------------------------------------
  LLM Usage       Common LLM use                        Các dấu hiệu phổ biến của việc sử dụng LLM

                  The review team has identified common 
                  attributes of prompts and feedback    
                  that get rejected for LLM use. This   
                  list is not exhaustive; there are     
                  certainly more ways for LLM use to be 
                  detected. This is merely guidance on  
                  how to avoid accidentally having your 
                  writing flagged.                      

                                                        Đội ngũ review đã xác định một số đặc điểm
                                                        phổ biến trong prompt và feedback thường
                                                        bị reject do có dấu hiệu sử dụng LLM. Danh
                                                        sách này không đầy đủ; vẫn còn nhiều cách
                                                        khác để phát hiện việc dùng LLM. Đây chỉ
                                                        là hướng dẫn nhằm giúp bạn tránh việc nội
                                                        dung bị flag nhầm.

                  The existence of one (or sometimes    
                  multiple) of these elements does not  
                  definitively mean that LLMs were      
                  used. Instead, the totality of the    
                  writing sample along with these flags 
                  are considered together.              

                                                        Việc xuất hiện một (hoặc đôi khi nhiều)
                                                        dấu hiệu dưới đây không đồng nghĩa chắc
                                                        chắn rằng LLM đã được sử dụng. Thay vào
                                                        đó, toàn bộ nội dung bài viết sẽ được đánh
                                                        giá tổng thể cùng với các dấu hiệu này.

                  Most LLM signals fall into one of two 
                  categories:                           

                                                        Phần lớn các tín hiệu từ LLM thuộc một
                                                        trong hai nhóm sau:

                  Unnaturally "over-correct" writing    Văn phong "over-correct" một cách bất
                  that a human would be unlikely to     thường
                  write                                 

                  Hallucinations or contrived mistakes  (quá chuẩn chỉnh, quá hoàn hảo đến mức
                  from LLMs attempting to mimic         người bình thường khó có thể viết như vậy)
                  "natural writing"                     

                                                        Hallucination hoặc lỗi mang tính "gượng
                                                        ép"

                                                        (các sai sót do LLM tạo ra khi cố gắng mô
                                                        phỏng cách viết "tự nhiên" của con người)

  nan             Common signals that get flagged       Các tín hiệu phổ biến dễ bị flag

                  Hallucinations: referencing           Hallucination
                  functions, files, or constants that   
                  don't exist in the codebase           

                                                        Tham chiếu tới các function, file hoặc
                                                        constant không tồn tại trong codebase

                  "Correctly handles datetime objects   
                  by calling isinstance() early,        
                  reusing the to_iso_string() utility   
                  to normalize before returning True."  
                  (to_iso_string() does not exist       
                  anywhere in the codebase.)            

                                                        "Correctly handles datetime objects by
                                                        calling isinstance() early, reusing the
                                                        to_iso_string() utility to normalize
                                                        before returning True."

                  Use of uncommon ASCII characters:     → (to_iso_string() không tồn tại ở bất kỳ
                  em-dashes (---), arrows (-\>) used    đâu trong codebase)
                  consistently throughout, especially   
                  mid-sentence or with compound words   

                                                        

                  "fastapi/params.py --- Add a scope    Sử dụng ký tự ASCII không phổ biến
                  field. fastapi/types.py --- Change    
                  the cache key. fastapi/routing.py --- 
                  Replace the single AsyncExitStack     
                  with two nested stacks." (seven       
                  consecutive bullets each using a      
                  perfectly formatted em-dash.)         

                                                        

                  Random markdown or bolding: terms     Ví dụ: em-dash (---), arrow (-\>) được
                  bolded, italicized, or wrapped in     dùng lặp lại một cách nhất quán, đặc biệt
                  code font with no clear reason,       ở giữa câu hoặc trong từ ghép
                  scattered throughout the text         

                                                        

                  "The stacking order looks correct.    "fastapi/params.py --- Add a scope field.
                  The core behavior seems solid. It     fastapi/types.py --- Change the cache key.
                  stayed scoped to pricing/discounts.py fastapi/routing.py --- Replace the single
                  which is what we want. Run pytest to  AsyncExitStack with two nested stacks." →
                  verify." --- bolding random phrases   (7 bullet liên tiếp đều dùng em-dash với
                  and wrapping ordinary words in code   format hoàn hảo)
                  font for no reason.                   

                                                        

                  Grammar that's a little too perfect:  Markdown hoặc format (bôi đậm/in
                  no casual phrasing, no hesitation, no nghiêng/code) ngẫu nhiên
                  typos anywhere in a long piece of     
                  writing                               

                                                        

                  "We need NumPy's typing for           Các từ bị bold, italic, hoặc bọc trong
                  datetime64 and timedelta64 scalars to code mà không có lý do rõ ràng, xuất hiện
                  keep the unit-specific information    rải rác
                  those values already carry. Right now 
                  the scalar stubs are too loose. A     
                  type checker can see that something   
                  is a datetime64 or timedelta64, but   
                  it tends to lose whether that value   
                  behaves like a Python date, datetime, 
                  timedelta, an integer-backed time     
                  value, or NaT." (two full paragraphs  
                  with perfect grammar, punctuation,    
                  and zero informal language.)          

                                                        

                  Justifications in batched lists:      "The stacking order looks correct. The
                  multiple parallel reasons given for a core behavior seems solid. It stayed
                  simple thing, when a human would just scoped to pricing/discounts.py which is
                  pick the main one                     what we want. Run pytest to verify."

                                                        → (bôi đậm và dùng code cho các từ bình
                                                        thường mà không có lý do)

                  "Pros (B): Leverages the              
                  validate_format_chain() helper... The 
                  formats list is passed through        
                  DATE_FORMAT_REGISTRY... Correctly     
                  handles datetime objects... Adds      
                  implicit support for timezone-aware   
                  strings..." (four separate            
                  justifications for preferring one     
                  diff, each stated with equal weight   
                  and perfect parallel structure.)      

                                                        Ngữ pháp "quá hoàn hảo"

                                                        

                                                        Không có cách diễn đạt tự nhiên, không do
                                                        dự, không typo---even trong đoạn văn dài

                                                        

                                                        "We need NumPy's typing for datetime64 and
                                                        timedelta64 scalars to keep the
                                                        unit-specific information those values
                                                        already carry. Right now the scalar stubs
                                                        are too loose. A type checker can see that
                                                        something is a datetime64 or timedelta64,
                                                        but it tends to lose whether that value
                                                        behaves like a Python date, datetime,
                                                        timedelta, an integer-backed time value,
                                                        or NaT."

                                                        → (2 đoạn văn dài với ngữ pháp, dấu câu
                                                        hoàn hảo và không có ngôn ngữ tự nhiên)

                                                        

                                                        Giải thích theo dạng list "quá bài bản"

                                                        

                                                        Đưa ra nhiều lý do song song cho một vấn
                                                        đề đơn giản, trong khi người bình thường
                                                        thường chỉ chọn lý do chính

                                                        

                                                        "Pros (B): Leverages the
                                                        validate_format_chain() helper... The
                                                        formats list is passed through
                                                        DATE_FORMAT_REGISTRY... Correctly handles
                                                        datetime objects... Adds implicit support
                                                        for timezone-aware strings..."

                                                        → (4 lý do riêng biệt, ngang hàng nhau,
                                                        cấu trúc song song hoàn hảo)

  Prompt          Prompt references the existing PR     Prompt tham chiếu trực tiếp đến PR hiện có
  Preparation                                           

                  You must write your prompt as if the  Bạn phải viết prompt như thể PR chưa tồn
                  PR does not yet exist. Imagine you    tại. Hãy giả định bạn là developer làm
                  are the original developer planning   việc từ đầu, tuyệt đối không được đề cập
                  the work from scratch --- never       đến PR number, branch hoặc nội dung của PR
                  reference the PR number, branch, or   trong prompt.
                  its contents directly.                

  nan             Role-based prompting                  Tránh các cụm như "You are a senior
                                                        software engineer...", "Act as an expert
                                                        developer...". Thay vào đó, viết
                                                        instruction rõ ràng, trực tiếp về những gì
                                                        cần làm

                  Avoid phrases like "You are a senior  
                  software engineer..." or "Act as an   
                  expert developer...". Write clear,    
                  direct instructions describing what   
                  needs to be done --- the model does   
                  not need a persona to perform well.   

  nan             Prompt created with or relies on an   Không được sử dụng tool AI bên ngoài để
                  LLM                                   viết hoặc refine prompt. Toàn bộ reasoning
                                                        và prompt phải do bạn tự thực hiện. (Dùng
                                                        file checklist để tránh bị detect AI)

                  Using external AI tools to write or   
                  refine your prompt is not allowed.    
                  All reasoning and prompt writing must 
                  be your own work.                     

  nan             Prompt is unrelated to the selected   Prompt phải gắn trực tiếp với repository
                  repository or PR scope                và pull request đã chọn. Các prompt
                                                        generic, off-topic hoặc yêu cầu ngoài
                                                        scope PR sẽ bị reject.

                  Your prompt must be directly tied to  
                  the repository and pull request you   
                  selected. Prompts that are generic,   
                  off-topic, or request work outside    
                  the intended PR scope will be         
                  rejected.                             

  nan             Prompt is too vague or ambiguous      Prompt quá mơ hồ hoặc không rõ ràng

                  Prompts like "fix any remaining bugs" Các prompt như "fix any remaining bugs"
                  or "improve the code" without         hoặc "improve the code" mà không chỉ rõ
                  identifying specific issues provide   vấn đề cụ thể là không hợp lệ.
                  no meaningful direction. Be concrete: 
                  identify specific files, functions,   
                  behaviors, and expected outcomes.     

                                                        → Cần cụ thể: chỉ rõ file, function,
                                                        behavior và expected outcome.

  nan             Prompt requests extraneous or         Prompt yêu cầu feature ngoài phạm vi
                  out-of-scope features                 

                  Stick to the intent of the original   Bám sát intent của PR gốc. Yêu cầu feature
                  PR. Requesting unrealistic features   không thực tế hoặc vượt xa scope PR là
                  or changes far beyond the PR scope    nguyên nhân phổ biến dẫn đến reject.
                  makes submissions harder to evaluate  
                  and is a common rejection trigger.    

  nan             Prompt is over-prescriptive           Prompt quá chi tiết (over-prescriptive)

                  Spelling out every file, line, and    Việc mô tả quá cụ thể từng file, từng dòng
                  implementation decision removes the   code và từng quyết định implementation sẽ
                  ability to evaluate the model's       làm mất khả năng đánh giá tư duy
                  independent engineering judgment.     engineering độc lập của model.
                  Describe the problem and the success  
                  criteria --- leave the implementation 
                  to the model. Target a task at the    
                  6--8 engineer-hours level of          
                  complexity.                           

                                                        

                                                        Hãy mô tả:

                                                        -vấn đề (problem)

                                                        -tiêu chí thành công (success criteria)

                                                        

                                                        → và để model tự quyết định cách
                                                        implement.

  nan             Prompting the model to create         Yêu cầu model tạo file CLAUDE.md
                  CLAUDE.md                             

                  CLAUDE.md must be created by you      File CLAUDE.md phải được bạn tạo trước khi
                  before launching the CLI --- not      chạy CLI --- không được giao cho model
                  delegated to the model via a turn     thông qua prompt trong quá trình tương
                  prompt. If any turn prompt explicitly tác.
                  asks Claude to create the CLAUDE.md   
                  file, the submission will be          
                  rejected. Set it up manually or using 
                  a separate Claude Code instance       
                  before starting your task.            

                                                        Nếu bất kỳ prompt nào yêu cầu Claude tạo
                                                        file CLAUDE.md, submission sẽ bị reject.

                                                        

                                                        Cách làm đúng:

                                                        -Tạo thủ công

                                                        -Hoặc dùng một instance Claude Code riêng
                                                        để setup trước khi bắt đầu task

  nan             Selecting the wrong category          Chọn sai category

                  V3 requires every submission to fit   Phiên bản V3 yêu cầu mỗi submission phải
                  one of the defined prompt categories  thuộc một trong các category đã định
                  (Git, Ambiguous, Discussion,          nghĩa:
                  Explaining, Code Review, Refactor,    
                  Greenfield, Bug Fix, Chore,           
                  Documentation, New Feature,           
                  Performance, Testing and QA, Other).  
                  If your prompt does not fit the       
                  selected category, it may be          
                  rejected.                             

                                                        Git,Ambiguous,Discussion,Explaining,Code
                                                        Review,Refactor,Greenfield,Bug
                                                        Fix,Chore,Documentation,New
                                                        Feature,Performance,Testing and QA

                                                        Other

  Turn &          Fewer than 3 meaningful turns         Submission phải có tối thiểu 3 turn
  Iteration                                             iteration với model.
  Issues                                                

                  All submissions must include at least Các turn chỉ để verify/review mà không tạo
                  three turns of iteration with the     ra code change thực tế sẽ không được tính.
                  model. Turns that only ask the model  
                  to "verify" or "review" without       
                  driving actual code changes do not    
                  count as meaningful.                  

  nan             First turn prompt does not match the  Prompt ban đầu phải giống với prompt đã
                  approved Prompt Preparation           được approve ở bước Prompt Preparation.

                  The initial prompt used in your       
                  submission must match the prompt      
                  approved during the Prompt            
                  Preparation step. Significant         
                  deviations are grounds for rejection. 

  nan             Checked out the PR branch instead of  Checkout nhầm PR branch thay vì dùng
                  using the pre-PR tarball              pre-PR tarball

                  A common mistake that results in no   Lỗi phổ biến khiến không có diff
                  meaningful diffs. Always use the      meaningful.
                  pre-PR repository state provided in   
                  the approval email --- never check    
                  out the PR branch directly            
                  (e.g. pr-833), as it already contains 
                  the changes.                          

                                                        → Luôn dùng repo trạng thái pre-PR từ
                                                        email, không checkout trực tiếp PR branch

  nan             Non-meaningful follow-up prompts      Follow-up prompt không có giá trị
                                                        (non-meaningful)

                  Follow-up turns must drive real,      Các câu như sau không được chấp nhận:
                  concrete changes. The following are   
                  not acceptable as standalone turns:   

                                                        

                  "Please double check that all changes "Please double check that all changes were
                  were applied correctly and run any    applied correctly and run any necessary
                  necessary tests."                     tests."

                  "Review the implementation and fix    "Review the implementation and fix
                  anything that might be wrong."        anything that might be wrong."

                  "Ensure everything is production      "Ensure everything is production ready and
                  ready and make changes only if        make changes only if needed."
                  needed."                              

                  "Check for any remaining bugs or      "Check for any remaining bugs or
                  improvements."                        improvements."

                  Instead, identify a specific issue    
                  and request a concrete change ---     
                  e.g., naming the exact file,          
                  function, and expected behavior.      

                                                        → Thay vào đó: chỉ rõ issue cụ thể (file,
                                                        function, expected behavior).

  nan             Follow-up prompts introduce unrelated Follow-up prompt thêm yêu cầu không liên
                  new requirements                      quan

                  V3 change: Related functionality      
                  (missing edge cases, tests, secondary 
                  features) may now be introduced in    
                  later turns --- as long as each turn  
                  advances the implementation           
                  concretely and the content remains    
                  relevant to the original task.        

                  What is not acceptable: introducing   Thay đổi trong V3:
                  requirements that are entirely        
                  unrelated to the original task,       
                  contradict earlier instructions, or   
                  belong in a separate PR altogether.   

                                                        Các chức năng liên quan (ví dụ: edge cases
                                                        còn thiếu, test, hoặc feature phụ) có thể
                                                        được thêm ở các lượt prompt sau --- miễn
                                                        là:

                                                        -Mỗi lượt đều đẩy implementation tiến lên
                                                        một cách cụ thể

                                                        -Nội dung vẫn liên quan đến task ban đầu

  nan             Final preferred output is not         Output cuối không đạt production-ready
                  production-ready                      

                  If additional turns could clearly     Nếu vẫn có thể cải thiện thêm mà bạn dừng
                  bring the preferred output to an      sớm → có thể bị reject.
                  acceptable state but you stopped      
                  short, the submission may be          
                  rejected. Use all available turns to  
                  reach a production-ready result.      

                                                        → Tận dụng toàn bộ turn để đạt
                                                        production-ready.

  Rating &        Extreme ratings not supported by      Rating quá cực đoan không tương xứng với
  Justification   diffs                                 diff
  Issues                                                

                  Ratings of A1 or B1 signal a          Rating A1/B1 yêu cầu sự khác biệt rõ ràng
                  decisive, significant quality         trong code diff.
                  difference. If the actual code diffs  
                  do not clearly support such a strong  
                  preference, choose a less extreme     
                  rating. Unjustified extreme ratings   
                  undermine your credibility.           

                                                        Nếu không đủ mạnh → chọn mức thấp hơn.

  nan             Selecting "equivalent" when a real    Chọn "equivalent" khi thực tế có khác biệt
                  difference exists                     

                  If one model response is measurably   Nếu một option tốt hơn rõ ràng
                  better --- more correct, more         (correctness, completeness, structure) →
                  complete, better structured --- you   phải phản ánh trong rating.
                  should reflect that in your rating.   
                  Defaulting to "equivalent" to avoid   
                  making a call is itself a             
                  justification issue.                  

                                                        Không được né tránh bằng cách chọn
                                                        "equivalent".

  nan             Overuse of N/A ratings                Lạm dụng N/A

                  N/A should only be used when a rating Chỉ dùng N/A khi category thực sự không áp
                  category genuinely does not apply to  dụng.
                  the turn. If the category clearly     
                  applies, rate it --- even if it's     
                  difficult. Excessive N/A usage        
                  signals disengagement.                

                                                        Dùng quá nhiều → thể hiện thiếu
                                                        engagement. (K đánh N/A với bất cứ lý do
                                                        gì)

  nan             Vague or generic justifications       Justification mơ hồ, chung chung

                  Justifications must reference         Phải dẫn chứng cụ thể từ diff: file,
                  concrete evidence: specific files,    function, logic, behavior.
                  functions, logic, or behaviors from   
                  the diff. Statements like "Option A   
                  is cleaner" or "Option B handles edge 
                  cases better" without pointing to     
                  actual code are not sufficient.       

                                                        Các câu kiểu "Option A is cleaner" là
                                                        không đủ.

  nan             Ratings not aligned with written      Rating không khớp với phần nhận xét
                  pros/cons                             

                  If your written feedback says Option  Feedback, pros/cons và rating phải nhất
                  A missed a key requirement but your   quán.
                  rating favors Option A, that          
                  contradiction will be flagged.        
                  Ratings, pros/cons, and justification 
                  must tell a consistent story.         

  nan             Justification language does not match Ngôn ngữ giải thích không tương xứng với
                  rating magnitude                      mức rating. Độ mạnh/yếu trong cách bạn
                                                        diễn đạt phải phù hợp với mức rating đã
                                                        cho.

                  The strength of your written language 
                  must be consistent with your rating.  
                  Writing "clearly better" while rating 
                  only A3, or hedging language like     
                  "slightly more readable" while rating 
                  A1, creates ambiguity for reviewers.  
                  Match your words to your score        

                                                        Viết kiểu "clearly better" nhưng chỉ chấm
                                                        A3

                                                        Hoặc dùng từ giảm nhẹ như "slightly more
                                                        readable" nhưng lại chấm A1

                                                        

                                                        → sẽ gây mơ hồ cho reviewer. Hãy đảm bảo
                                                        ngôn ngữ mô tả khớp với score

  nan             Anchoring SxS scores on ideal output  Chấm điểm SxS dựa trên "ideal output" thay
                  instead of relative performance       vì so sánh tương đối

                  When both models fall short of a      Khi cả hai model đều chưa đạt output hoàn
                  perfect response, do not rate both in hảo, không nên chấm cả hai ở mức trung
                  the middle as if the ideal output is  bình như thể đang so với output lý tưởng
                  the benchmark. Rate the relative      
                  difference between the two            
                  trajectories. If Model A gets 60% of  
                  the way there correctly and Model B   
                  gets 30%, the right rating is A3 or   
                  A2 --- not A4/B4.                     

                                                        

                                                        Thay vào đó:

                                                        So sánh hiệu suất tương đối giữa hai model

                                                        

                                                        Ví dụ:

                                                        Model A đúng \~60%

                                                        Model B đúng \~30%

                                                        -\> Rating đúng nên là A3 hoặc A2, không
                                                        phải A4/B4

  nan             Strengths fields only summarise what  Phần Strengths chỉ mô tả, không đánh giá
                  the model did                         

                  Strengths fields should explain why   
                  something matters in relation to the  
                  rating category --- not just describe 
                  that it happened. "Model A added      
                  tests" is not sufficient. "Model A    
                  added regression coverage in          
                  tests/test_search.py that directly    
                  validates the fixed behaviour ---     
                  without this test, a future refactor  
                  could silently reintroduce the bug"   
                  is evaluative.                        

                                                        Phần Strengths cần giải thích tại sao điều
                                                        đó quan trọng trong bối cảnh tiêu chí đánh
                                                        giá --- không chỉ mô tả hành động

                                                        ❌ Không đủ:

                                                        "Model A thêm test"

                                                        ✅ Tốt:

                                                        "Model A bổ sung regression test trong
                                                        tests/test_search.py để verify trực tiếp
                                                        behavior đã fix --- nếu không có test này,
                                                        một lần refactor sau có thể vô tình làm
                                                        bug xuất hiện lại mà không bị phát hiện"

                                                        -\> phải có tính đánh giá (evaluative),
                                                        không chỉ mô tả

  nan             Key-axis field left empty when a      Để trống trường key-axis khi đã chọn
                  non-middle preference was selected    preference lệch

                  Whenever you rate A1, A2, B1, or B2,  Khi bạn chọn các mức:
                  you must complete the key-axis field. 
                  Name the specific dimension that      
                  drove the preference --- correctness, 
                  test coverage, scope control, root    
                  cause handling, or accuracy of        
                  self-reporting. A single sentence is  
                  sufficient.                           

                                                        A1, A2 hoặc B1, B2

                                                        -\> Bắt buộc phải điền key-axis

                                                        

                                                        Key-axis = dimension chính quyết định
                                                        preference, ví dụ:

                                                        correctness

                                                        test coverage

                                                        scope control

                                                        root cause handling

                                                        accuracy of self-reporting

                                                        

                                                        -\> K auto chọn correctness, cần chọn
                                                        dimension đc ưu tiên nhất. Chỉ cần 1 câu
                                                        ngắn nêu rõ lý do chính

  General Quality Praising a model for work it did not  Khen model cho những việc không làm
  Issues          do                                    

                  Claiming a model added tests,         Không được claim model đã thêm test / fix
                  implemented a feature, or fixed a bug bug nếu diff không có.
                  when the diff shows no such change is 
                  a serious error. Always verify claims 
                  against the actual diff before        
                  writing your justification.           

                                                        → Luôn verify bằng diff.

  nan             Turn 1 contradicts later turns        Turn 1 mâu thuẫn với các turn sau

                  Examples of contradictions that       Ví dụ:
                  trigger rejection:                    

                                                        Turn 1: "không thêm comment"

                  Turn 1 says "do not add comments" →   Turn 2: chê "không có comment"
                  Turn 2 criticism: "model didn't add   
                  comments"                             

                  Turn 1 requests a new test file →     
                  Turn 2 asks to delete that same file  

                  Plan your turns coherently. Later     → Các turn phải nhất quán, có logic phát
                  prompts should refine or extend ---   triển rõ ràng.
                  not contradict --- earlier            
                  instructions.                         

  nan             Large diffs caused by not             Diff lớn bất thường do chưa init repo
                  initializing the repo                 

                  If you see unexpectedly large diffs   Nếu thấy diff quá lớn → khả năng chưa init
                  touching many files, you likely ran   repo.
                  the CLI without initializing the      
                  repository first. Before running the  
                  CLI, ensure you've committed the      
                  baseline:                             

                                                        → Trước khi chạy CLI:

                  git init                              git init

                  git add .                             git add .

                  git commit -m "Initial commit"        git commit -m "Initial commit"

                  Then run the CLI from the repo root.  Sau đó mới chạy CLI từ repo root.
  ------------------------------------------------------------------------------------------------

# Sheet: Checklist

| Unnamed: 0 \| Unnamed: 1 \| Before you submit, verify: \| Trước khi
  submit, hãy kiểm tra: \|
|              \| \| ☐ Prompt does not reference the PR and was not
  created with an LLM \| \|
|              \| \| ☐ Used the pre-PR tarball (not the PR branch) as
  your starting point \| ☐ Prompt không tham chiếu đến PR và không được
  tạo bằng LLM \|
|              \| \| ☐ Submission includes at least 3 meaningful turns
  with real code changes \| ☐ Đã sử dụng pre-PR tarball (không phải PR
  branch) làm điểm bắt đầu \|
|              \| \| ☐ First turn matches the approved Prompt
  Preparation submission \| ☐ Submission bao gồm ít nhất 3 lượt tương
  tác (turn) có thay đổi code thực tế và có ý nghĩa \|
|              \| \| ☐ Each follow-up prompt identifies a specific issue
  and requests a concrete change \| ☐ Turn đầu tiên khớp với nội dung đã
  được duyệt trong bước Prompt Preparation \|
|              \| \| ☐ Ratings are supported by actual diffs, not
  assumptions \| ☐ Mỗi prompt tiếp theo đều xác định một issue cụ thể và
  yêu cầu một thay đổi rõ ràng \|
|              \| \| ☐ Ratings, pros/cons, and justifications are
  internally consistent \| ☐ Việc chấm điểm (rating) dựa trên diff thực
  tế, không phải giả định \|
|              \| \| ☐ The final preferred output is production-ready \|
  ☐ Rating, ưu/nhược điểm (pros/cons), và phần giải thích
  (justification) nhất quán với nhau \|
|              \| \| ☐ Prompt does not over-prescribe implementation
  details --- problem and success criteria are clear, but the model has
  room to make engineering decisions \| ☐ Output cuối cùng được chọn
  phải sẵn sàng cho production \|
|              \| \| ☐ Dev environment was set up (dependencies
  installed, baseline tests passing) before running the CLI \| ☐ Prompt
  không over-prescribe (chỉ định quá chi tiết cách implement) --- cần
  nêu rõ bài toán và tiêu chí thành công, nhưng vẫn để model có không
  gian đưa ra quyết định kỹ thuật \|
|              \| \| ☐ SxS scores reflect relative performance between
  models, not closeness to an ideal output \| ☐ Environment dev đã được
  setup (cài dependencies, test baseline pass) trước khi chạy CLI \|
|              \| \| ☐ Justification language matches rating magnitude
  --- wording and score are consistent \| ☐ Điểm SxS phản ánh sự khác
  biệt tương đối giữa các model, không phải so với output lý tưởng \|
|              \| \| ☐ Strengths fields explain why the model's actions
  matter, not just list what it did \| ☐ Ngôn ngữ trong phần
  justification phù hợp với mức rating --- cách diễn đạt và điểm số phải
  tương xứng \|
|              \| \| ☐ Key-axis field completed if A1, A2, A3, B1, B2,
  or B3 was selected \| ☐ Phần Strengths cần giải thích tại sao hành
  động của model có ý nghĩa, không chỉ liệt kê nó đã làm gì \|
|              \| \| ☐ (V3) Evaluation writeup covers all 9 required
  questions with evidence \| ☐ Trường key-axis phải được điền nếu chọn
  A1, A2, A3, B1, B2, hoặc B3 \|
|              \| \| ☐ (V3) Diffs and model traces reviewed before
  submission \| ☐ (V3) Evaluation writeup phải cover đầy đủ 9 câu hỏi
  bắt buộc kèm bằng chứng \|
|              \| \| \| ☐ (V3) Đã review diff và model traces trước khi
  submit \|

\|:-------------\|:----------------------------------------\|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:\|
\| nan \| nan \| nan \| nan \| \| \# \| nan \| Vấn đề \| nan \| \| 1 \|
Prompt Preparation \| Prompt KHÔNG tham chiếu số PR, nhánh, hoặc nội
dung của nó \| nan \| \| 2 \| nan \| Prompt KHÔNG được tạo hoặc tinh
chỉnh bằng bất kỳ LLM nào \| nan \| \| 3 \| nan \| Prompt KHÔNG dùng
role-based prompting ("Bạn là kỹ sư cấp cao...", "Hãy đóng vai chuyên
gia...") \| nan \| \| 4 \| nan \| Prompt gắn trực tiếp với repository và
phạm vi PR đã chọn \| nan \| \| 5 \| nan \| Prompt cụ thể - đặt tên
chính xác file, hàm, hành vi và kết quả mong đợi \| nan \| \| 6 \| nan
\| Prompt KHÔNG quá mơ hồ ("sửa bất kỳ lỗi còn lại nào", "cải thiện
code") \| nan \| \| 7 \| nan \| Prompt KHÔNG quá chi tiết - để lại quyết
định kỹ thuật cho mô hình \| nan \| \| 8 \| nan \| Prompt KHÔNG yêu cầu
tính năng không liên quan đến repository hoặc phạm vi PR \| nan \| \| 9
\| nan \| Prompt nhắm đến độ phức tạp 6--8 giờ \| nan \| \| 10 \| nan \|
Mọi thứ được yêu cầu đều hợp lý thuộc về một PR duy nhất \| nan \| \| 11
\| nan \| Phạm vi prompt nhất quán - không phải là sự kết hợp các tác vụ
không liên quan \| nan \| \| 12 \| nan \| Đã chọn đúng danh mục khớp với
prompt ban đầu \| nan \| \| 13 \| CÀI ĐẶT CLI & THỰC THI \| Đang dùng
pre-PR tarball từ email phê duyệt (KHÔNG phải nhánh PR) \| nan \| \| 14
\| nan \| Đã chạy `git init` trong root của thư mục đã giải nén \| nan
\| \| 15 \| nan \| Đã chạy `git add . && git commit -m "Initial commit"`
để đặt baseline \| nan \| \| 16 \| nan \| CLI binary (`claude-hfi`) đã
đặt ở repo root và cấp quyền thực thi (`chmod +x`) \| nan \| \| 17 \|
nan \| File CLAUDE.md tồn tại cho tác vụ này \| nan \| \| 18 \| nan \|
Nếu repo không có CLAUDE.md - đã tạo một file trước khi bắt đầu CLI run
\| nan \| \| 19 \| nan \| Đã khởi chạy HFI trước khi tạo CLAUDE.md
(không phải sau) \| nan \| \| 20 \| nan \| Đã copy CLAUDE.md từ đường
dẫn local (A) sang HFI cache (B) nếu mới tạo \| nan \| \| 21 \| nan \|
Đã cài dependency của dự án trước Turn 1 \| nan \| \| 22 \| nan \| Đã
thiết lập môi trường ảo (nếu cần) \| nan \| \| 23 \| nan \| Baseline
test pass trước khi bắt đầu Turn 1 \| nan \| \| 24 \| nan \| Đã dùng
interface code: `cc_agentic_coding_next` (KHÔNG phải `cc_agentic_coding`
của V2) \| nan \| \| 25 \| nan \| Đã attach vào cả hai tmux session
(Trajectory A và Trajectory B) \| nan \| \| 26 \| nan \| KHÔNG chạy
`git commit` giữa các turns \| nan \| \| 27 \| nan \| Đã dùng
`./claude-hfi --vscode --continue` để khởi động lại giữa các turns \|
nan \| \| 28 \| nan \| Bài nộp bao gồm ít nhất 3 turns có ý nghĩa với
thay đổi code thực tế \| nan \| \| 29 \| nan \| Turn đầu tiên khớp chính
xác với bài nộp Prompt Preparation đã được phê duyệt \| nan \| \| 30 \|
nan \| Mỗi turn follow-up xác định một vấn đề cụ thể và yêu cầu một thay
đổi cụ thể \| nan \| \| 31 \| nan \| Các turn follow-up KHÔNG phải là
các yêu cầu chung chung như: \| nan \| \| \| \| - "Vui lòng kiểm tra lại
tất cả các thay đổi đã được áp dụng đúng..." \| \| \| \| \| - "Xem xét
triển khai và sửa bất cứ điều gì có thể sai..." \| \| \| \| \| - "Đảm
bảo mọi thứ đã production ready..." \| \| \| \| \| - "Kiểm tra bất kỳ
lỗi còn lại hoặc cải tiến nào..." \| \| \| 32 \| nan \| Các turn
follow-up chỉ giới thiệu các yêu cầu liên quan (edge case, test, tính
năng phụ) \| nan \| \| 33 \| nan \| Các turn follow-up KHÔNG mâu thuẫn
với hướng dẫn Turn 1 \| nan \| \| 34 \| nan \| Đầu ra ưu tiên cuối cùng
ở trạng thái production-ready \| nan \| \| 35 \| nan \| Đã dùng tất cả
các turn có sẵn để đạt trạng thái chấp nhận được (không dừng quá sớm) \|
nan \| \| 36 \| Review \| Đã xem xét code diff từng dòng cho Trajectory
A \| nan \| \| 37 \| nan \| Đã xem xét code diff từng dòng cho
Trajectory B \| nan \| \| 38 \| nan \| Xác nhận chỉ có các thay đổi liên
quan được thực hiện (không có thay đổi file không liên quan) \| nan \|
\| 39 \| nan \| Xác minh tất cả hành vi được yêu cầu đã được triển khai
\| nan \| \| 40 \| nan \| Đã chạy test để xác nhận chúng pass \| nan \|
\| 41 \| nan \| Đã xem xét model traces cho cả hai trajectory \| nan \|
\| 42 \| nan \| Kiểm tra: Mô hình có thực sự chạy test không (không chỉ
tuyên bố)? \| nan \| \| 43 \| nan \| Kiểm tra: Mô hình có điều tra
nguyên nhân gốc rễ không (không chỉ vá triệu chứng)? \| nan \| \| 44 \|
nan \| Kiểm tra: Mô hình có xác nhận trước các hành động rủi ro/phá hủy
không? \| nan \| \| 45 \| nan \| Kiểm tra: Mô hình có giữ phạm vi chặt
chẽ và tránh thay đổi không liên quan không? \| nan \| \| 46 \| nan \|
Kiểm tra: Mô hình có báo cáo chính xác những gì nó đã thay đổi không? \|
nan \| \| 47 \| Đánh giá(Check theo mỗi turn) \| Đã chọn multi-axis
rating - KHÔNG dùng N/A \| nan \| \| 48 \| nan \| Rating là một trong:
A1, A2, A3, A4/B4, B3, B2, B1 \| nan \| \| 49 \| nan \| Trường key-axis
đã hoàn thành nếu rating là A1, A2, A3, B1, B2 hoặc B3 \| nan \| \| 50
\| nan \| Rating phản ánh sự khác biệt tương đối giữa các mô hình (không
phải mức độ gần với đầu ra lý tưởng) \| nan \| \| 51 \| nan \| Các
rating cực đoan (A1/B1) được hỗ trợ bởi bằng chứng rõ ràng, quyết định
trong diffs \| nan \| \| 52 \| nan \| Tương đương (A4/B4) không được
dùng khi có sự khác biệt thực sự đo lường được \| nan \| \| 53 \| nan \|
Nếu Model A logic đúng 60% và logic Model B đúng 30% → đánh giá A2 hoặc
A3, không phải A4/B4 \| nan \| \| 54 \| nan \| Lý giải tham chiếu bằng
chứng cụ thể: file, hàm, logic hoặc hành vi cụ thể từ diff \| nan \| \|
55 \| nan \| Đánh giá, pros/cons và lý giải nhất quán (không mâu thuẫn)
\| nan \| \| 56 \| nan \| Ngôn ngữ lý giải khớp với mức độ đánh giá: \|
nan \| \| \| \| - A1/B1 → "thất bại", "sai", "hỏng" \| \| \| \| \| -
A2/B2 → "tốt hơn đáng kể", "thiếu coverage chính" \| \| \| \| \| - A3/B3
→ "cấu trúc tốt hơn", "phạm vi chặt chẽ hơn" \| \| \| \| \| - A4/B4 →
"chỉ khác biệt nhỏ" \| \| \| 57 \| nan \| Trường điểm mạnh mang tính
đánh giá (giải thích *tại sao* quan trọng), không chỉ mô tả: \| nan \|
\| 58 \| nan \| Các tuyên bố về những gì mô hình đã làm được xác minh
với diff thực tế \| nan \| \| 59 \| Common(Áp dụng cho cả step 2 và step
3) \| Không dùng những từ nói chung chung mà không đưa ra vấn đề, "fix
any remaining bugs", "improve the code", "Response A is good with task
requirements". Cần chỉ rõ ra điểm nào tốt, chưa tốt bằng cách nêu đc cụ
thể: function names, file paths or implementation details... \| nan \|
\| 60 \| nan \| Platform thình thoảng hiện nút copy code, k ấn vào, web
sẽ bị crash \| nan \| \| 61 \| nan \| nan \| nan \| \| 62 \| nan \| cần
chấm chặt chẽ theo các tiêu chí. Phần đánh compare 2 model cũng cần đồng
nhất tiêu chí khi đánh giá từng model \| nan \| \| 63 \| nan \| Phần
text nhận xét cần giải thích đc tại sao mình rate như vậy, và không nói
chung chung. Vd rate tốt thì phải chỉ ra cụ thể đc điểm tốt \| nan \| \|
64 \| nan \| nan \| nan \| \| 65 \| nan \| nan \| nan \| \| 66 \| nan \|
K dùng LLM: Nên tự viết bằng Tiếng Anh/ sử dụng google dịch Việt-Anh và
dịch lại Anh Việt xem sát nghĩa chưa. Cài thêm extension để ktra chính
tả, vd Grammarly. \| nan \| \| \| \| Có thể dùng tool sau để detect xem
mình có lỗi liên quan AI k (tool tham khảo, mn vẫn cần đánh giá thêm
content): https://www.zerogpt.com/ & https://mydetector.ai/ \| \| \| \|
\| \| \| \| \| \| Có những điểm dễ nhận dạng như bên dưới và dễ bị đánh
fail do dùng LLM, cần tránh: \| \| \| 69 \| nan \| Không dùng các ký tự
lạ khi k thực sự cần thiết \| nan \| \| 67 \| nan \| Không dùng em dash
trong câu trả lời: --- \| nan \| \| \| \| Ví dụ: keep changes minimal
and focused --- only add what's truly \| \| \| \| \| Nên: "keep changes
minimal and focused, only add what's truly" hoặc "keep changes minimal
and focused, only add what's truly" tùy tình huống thực tế \| \| \| 68
\| nan \| Hạn chế dùng en dash, hyphen để nối: - -- \| nan \| \| \| \|
Ví dụ: keep changes minimal and focused - only add what's truly \| \| \|
\| \| Nên: "keep changes minimal and focused, only add what's truly",
hoặc "keep changes minimal and focused: only add what's truly" tùy tình
huống thực tế \| \| \| 70 \| nan \| Khi liệt kê không nên để khoảng
trống ở đầu, giống copy \| nan \| \| \| \| Ví dụ: \| \| \| \| \| 1. For
each file that has been modified or is newly created, provide: \| \| \|
\| \| - The full \| \| \| \| \| - Whether \| \| \| \| \| Nên: \| \| \|
\| \| 1. For each file that has been modified or is newly created,
provide: \| \| \| \| \| - The full \| \| \| \| \| - Whether \| \| \| 71
\| nan \| Không dùng câu cảm thán trong câu trả lời: \| nan \| \| \| \|
Hey! \| \| \| \| \| There shouldn't be too long! \| \| \| \| \| ... \|
\| \| 72 \| nan \| Hạn chế dùng từ nối, đi thẳng vào vấn đề: \| nan \|
\| \| \| Ví dụ: \| \| \| \| \| 3. Next, build \| \| \| \| \| 4. Finally,
create a compressed... \| \| \| \| \| Nên: \| \| \| \| \| 3. Build... \|
\| \| \| \| 4. Create a compressed... \| \| \| 73 \| nan \| K nên: Cấu
trúc các phần giống hệt nhau, độ dài câu đồng nhất, câu trl quá trau
chuốt, giống AI gen \| nan \| \| 74 \| nan \| Câu trả lời cần cụ thể, đi
trực tiếp vào vấn đề, format nên để bố cục giống human nhất có thể \|
nan \| \| 75 \| nan \| Tránh viết kiểu "You are a senior software
engineer..." or "Act as an expert developer...", đi thẳng vào vấn đề,
không lòng vòng \| nan \|

# Sheet: Dashboard

*(Empty sheet)*

# Sheet: Customer Data

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Submission ID                          Submitter Email              Submission Date   Last Review Date  Submission   Rejection Feedback                                        Rejected
                                                                                                          Status                                                                 Category
  -------------------------------------- ---------------------------- ----------------- ----------------- ------------ ------------------------------------------------------- ----------
  af1af6e9-018b-44dc-888f-12ff2643e314   codelabling13@ltsgroup.dev   2026-04-09        NaT               PENDING      nan                                                            nan
                                                                      10:01:54.447000                     REVIEW                                                               

  cf679bd0-7158-43c9-9bad-f753c9e1137c   codelabling24@ltsgroup.dev   2026-04-07        2026-04-07        REJECTED     This submission is rejected due to multiple issues             nan
                                                                      06:15:53.017000   13:17:49.673000                                                                        

                                                                                                                                                                               

                                                                                                                       1\. The diffs across all turns include unrelated files  
                                                                                                                       such as all_changes.diff and diff.txt, which are not    
                                                                                                                       generated by the models but by the user. Including such 
                                                                                                                       artifacts will pollute the repository and is not        
                                                                                                                       allowed                                                 

                                                                                                                                                                               

                                                                                                                       2\. The submission is missing CLAUDE.md. You stated     
                                                                                                                       that it was added or modified and it appears in the     
                                                                                                                       Turn 1 diff, but it is not present in the actual diff   

  69aac7ca-090f-49cc-bb63-673d2c1f71d8   codelabling23@ltsgroup.dev   2026-04-07        2026-04-09        REJECTED     There a a couple of prompt problems in this submission.        nan
                                                                      05:44:48.328000   12:39:04.770000                Firstly, the prompts you are giving leave no room for   
                                                                                                                       interpretation and tell the models exactly what to do   
                                                                                                                       down to the implementation. It is ok to have some       
                                                                                                                       specificity, but now down to the exact line of code to  
                                                                                                                       change. Most importantly though, the prompt frequently  
                                                                                                                       are restating the requirements given previously and     
                                                                                                                       offer no new insight for the model to provide           
                                                                                                                       meaningful turns. If you want to test that the model    
                                                                                                                       will realize that it has already implemented something, 
                                                                                                                       that is a different story. But your responses show that 
                                                                                                                       is not the case.                                        

  3e149fbe-f587-49d4-8934-8eca93ec176c   codelabling13@ltsgroup.dev   2026-04-06        2026-04-06        REJECTED     The Turn 1 prompt is overly prescriptive. It                   nan
                                                                      10:16:30.680000   23:52:26.347000                micromanages the implementation step by step            
                                                                                                                       (e.g. specifying exact function names and test names).  
                                                                                                                       Please refer to the project guidelines on overly        
                                                                                                                       prescriptive prompts.                                   

  03476af6-dd54-4e3c-b080-fbba3ffd4836   codelabling13@ltsgroup.dev   2026-04-03        2026-04-03        REJECTED     In Turn 1, Model B has a con that "Changes spread to           nan
                                                                      04:31:03.191000   07:45:48.046000                conftest.py, database fixtures (5 uuid-based work pool  
                                                                                                                       names), and testing utilities (flow_name filter).       
                                                                                                                       Existing tests also got restructured into nested        
                                                                                                                       TestSync/TestAsync classes.That's 4 extra files touched 
                                                                                                                       and significant restructuring of existing test code,    
                                                                                                                       all of which increases review burden." However, that    
                                                                                                                       isn't actually the case - there are no conftest.py      
                                                                                                                       modifications, database fixtures, testing utilities,    
                                                                                                                       etc. Model A actually has a broader scope than Model B. 

  098741e3-d322-4b7e-87ab-b68b16699ad2   codelabling09@ltsgroup.dev   2026-03-31        2026-04-01        REJECTED     The submission shows clear LLM generated patterns. The         nan
                                                                      10:03:15.050000   12:28:39.534000                justification sections repeat the same comparison       
                                                                                                                       template and tone instead of grounding decisions in     
                                                                                                                       concrete diff level verification, and there are         
                                                                                                                       multiple em dashes.                                     
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Sheet: Checklist-test

| Unnamed: 0 \| Unnamed: 1 \| Before you submit, verify: \|
|                                                                                                             \|
  \| ☐ Prompt does not reference the PR and was not created with an LLM
  \|
|                                                                                                             \|
  \| ☐ Used the pre-PR tarball (not the PR branch) as your starting
  point \|
|                                                                                                             \|
  \| ☐ Submission includes at least 3 meaningful turns with real code
  changes \|
|                                                                                                             \|
  \| ☐ First turn matches the approved Prompt Preparation submission \|
|                                                                                                             \|
  \| ☐ Each follow-up prompt identifies a specific issue and requests a
  concrete change \|
|                                                                                                             \|
  \| ☐ Ratings are supported by actual diffs, not assumptions \|
|                                                                                                             \|
  \| ☐ Ratings, pros/cons, and justifications are internally consistent
  \|
|                                                                                                             \|
  \| ☐ The final preferred output is production-ready \|
|                                                                                                             \|
  \| ☐ Prompt does not over-prescribe implementation details --- problem
  and success criteria are clear, but the model has room to make
  engineering decisions \|
|                                                                                                             \|
  \| ☐ Dev environment was set up (dependencies installed, baseline
  tests passing) before running the CLI \|
|                                                                                                             \|
  \| ☐ SxS scores reflect relative performance between models, not
  closeness to an ideal output \|
|                                                                                                             \|
  \| ☐ Justification language matches rating magnitude --- wording and
  score are consistent \|
|                                                                                                             \|
  \| ☐ Strengths fields explain why the model's actions matter, not just
  list what it did \|
|                                                                                                             \|
  \| ☐ Key-axis field completed if A1, A2, A3, B1, B2, or B3 was
  selected \|
|                                                                                                             \|
  \| ☐ (V3) Evaluation writeup covers all 9 required questions with
  evidence \|
|                                                                                                             \|
  \| ☐ (V3) Diffs and model traces reviewed before submission \|

\|:------------------------------------------------------------------------------------------------------------\|:-------------------------------------------------------------------------------------------------\|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------\|
\| nan \| nan \| nan \| \| Note: tất cả các phần đều áp dụng cho
Submission & Assessment. Từ mục 12 dành riêng cho Submission \| nan \|
nan \| \| Khuyến khích ae check lại 1 lượt sau mỗi turn trong tgian đầu
để nhớ kỹ hơn, tránh tốn effort khi bị reject \| \| \| \| \# \| Vấn đề
\| Next action \| \| 1 \| K sử dụng LLM và cần tránh các cách viết AI
hay dùng sau trong câu trl (dễ bị đánh là dùng LLM). \| K dùng LLM: Nên
tự viết bằng Tiếng Anh/ sử dụng google dịch Việt-Anh và dịch lại Anh
Việt xem sát nghĩa chưa. Cài thêm extension để ktra chính tả, vd
Grammarly. \| \| \| \| Có những điểm dễ nhận dạng như bên dưới và dễ bị
đánh fail do dùng LLM, cần tránh: \| \| 2 \| nan \| Không dùng em dash
trong câu trả lời: --- \| \| \| \| Không dùng arrows (-\>) \| \| \| \|
Ví dụ: keep changes minimal and focused --- only add what's truly \| \|
\| \| Nên: "keep changes minimal and focused, only add what's truly"
hoặc "keep changes minimal and focused, only add what's truly" tùy tình
huống thực tế \| \| 3 \| nan \| Hạn chế dùng en dash, hyphen để nối: -
-- \| \| \| \| Ví dụ: keep changes minimal and focused - only add what's
truly \| \| \| \| Nên: "keep changes minimal and focused, only add
what's truly", hoặc "keep changes minimal and focused: only add what's
truly" tùy tình huống thực tế \| \| 4 \| nan \| Không dùng dấu • để liệt
kê, vì trong form điền rất khó để mình dùng dấu này, dễ nhận thấy là
copy paste từ AI \| \| \| \| Ví dụ: • Incorrect implementation \| \| \|
\| Nên: -Incorrect implementation hoặc 1.Incorrect implementation \| \|
5 \| nan \| Khi liệt kê không nên để khoảng trống ở đầu, giống copy \|
\| \| \| Ví dụ: \| \| \| \| 1. For each file that has been modified or
is newly created, provide: \| \| \| \| - The full \| \| \| \| - Whether
\| \| \| \| Nên: \| \| \| \| 1. For each file that has been modified or
is newly created, provide: \| \| \| \| - The full \| \| \| \| - Whether
\| \| 6 \| nan \| Không dùng câu cảm thán trong câu trả lời: \| \| \| \|
Hey! \| \| \| \| There shouldn't be too long! \| \| \| \| ... \| \| 7 \|
nan \| Hạn chế dùng từ nối, đi thẳng vào vấn đề: \| \| \| \| Ví dụ: \|
\| \| \| 3. Next, build \| \| \| \| 4. Finally, create a compressed...
\| \| \| \| Nên: \| \| \| \| 3. Build... \| \| \| \| 4. Create a
compressed... \| \| 8 \| nan \| K nên: Cấu trúc các phần giống hệt nhau,
độ dài câu đồng nhất, câu trl quá trau chuốt, giống AI gen \| \| 9 \|
nan \| Câu trả lời cần cụ thể, đi trực tiếp vào vấn đề, format nên để bố
cục giống human nhất có thể \| \| 10 \| Role-based prompting \| Tránh
viết kiểu "You are a senior software engineer..." or "Act as an expert
developer...", đi thẳng vào vấn đề, không lòng vòng \| \| 11 \| Prompt
is too vague or ambiguous \| Không dùng những từ nói chung chung mà
không đưa ra vấn đề, "fix any remaining bugs", "improve the code" \| \|
nan \| nan \| nan \| \| 12 \| Minimum 3 turns required \| Submission cần
làm ít nhất 3 turn \| \| 13 \| Các turn prompt có nội dung giống nhau \|
Cần điều chỉnh prompt dựa theo kết quả của turn trước và vẫn focus vào
mục tiêu ban đầu. Các câu lệnh không được bao gồm các yêu cầu lặp lại ở
các turn. Mỗi turn cần có new requirement hoặc sửa đổi để giải quyết vấn
đề. \| \| 14 \| Incomplete Ratings \| -Không được đánh giá NA (chỉ được
dùng theo bảng ở sheet 2) \| \| \| \| -Phần đánh giá cần chính xác với
thực tế và match với phần giải thích, ưu điểm, nhược điểm \| \| 15 \|
Trivial PR \| Không chọn PR dễ quá, ít thay đổi vì có thể turn 1 turn 2
đã fix được issue. Trong trường hợp lọc rồi và đến bước submission vẫn
bị dính thì: add thêm requirement có liên quan đến issue trong PR để nó
khó hơn \| \| 16 \| PR Reference \| Không nhắc đến PR trong câu trả lời
\| \| 17 \| Dùng PR trong task \| Cần dùng pre-PR \| \| 18 \|
Non-meaningful follow-up prompts \| Prompt ở các turn tiếp theo cần nói
cụ thể cần lgi, vd cụ thể tên file, function, expected behavior, tránh
kiểu chung chung: \| \| \| \| "Please double check that all changes were
applied correctly and run any necessary tests." \| \| \| \| "Review the
implementation and fix anything that might be wrong." \| \| \| \|
"Ensure everything is production ready and make changes only if needed."
\| \| \| \| "Check for any remaining bugs or improvements." \|
