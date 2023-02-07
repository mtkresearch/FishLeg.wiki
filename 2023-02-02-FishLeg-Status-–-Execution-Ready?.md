2023-02-03: Minutes of meeting “FishLeg Status – Execution Ready?” 

### FishLeg Library
Key Points summarised:
1.	DS: Strategically, to favour visibility and reach of the FishLeg library we should go beyond publishing the library on GitHub. One key channel to do that is for example to collaborate with authors of other models/works with visibility and help them improving their future iterations of their model (such as YOLO) by using our framework (instead of Adam for example).
FF and JRG: Yes, to maximise impact and reach of the library we have currently planned to liaise with PyTorch torch.optim and Hugging Face to make the library publicly available. On top of this, we think that introducing publicly our library at the ICLR spotlight will be especially valuable for this. What DS has just raised is a very valuable point and strategy. We will include this to maximise our reach and impact. 
Actionable: Assign resources to outreach to YOLO developers (and other models) and liaise with them; execute while experiments are running for both projects. Prepare library for public distribution before ICLR presentation and get in touch with torch.optim to plan ahead.

### FishLeg Pruning
Key Points summarised:
1.	DS: In the value proposition, what does lower computational cost and better performance mean specifically?
FF: Lower computational cost to reach the same level of pruning, and also when reaching the same level of pruning we expect better performance (less loss in performance compared to the pre-trained dense model). This means that for equally performing model, we should be able to get more pruned networks by using fishleg – therefore reducing the computational cost of these models.
DS: Ok, then we should focus on small models for the first paper, like UNet – the application to larger models will come just in the future. So just to test and develop the method, we can stick to smaller models.
Actionable: Reconsider next steps and look for smaller size benchmarks. Look for more related literature and adjust planning. 

### FishLeg Finetuning
Key Points summarised:
1.	DS: Why we decided for this paper as comparison/benchmark (referring to BLOOM+1)? We are only limiting ourself to low resource datasets.
JRG: We are operating on this idea that this solution will be used in the company and finetuning for clients with limited size datasets.
Actionable: Investigate more literature review.
2.	DS: Why are you going to use adaptors in the small BLOOM? I believe the paper will not be accepted because this model can be finetuned fully on a single GPU with the right size.
JRG: This is thought as a toy problem that we want to scale to larger models; moreover, the use of adapter layers shows better performance than full finetuning in continual learning but we will keep this in mind when planning.
Actionable: Keep looking for new upcoming literature, and checking comments of referees of the BLOOM+1 paper. This will be taken into consideration during the next 15 days of experiment planning.
