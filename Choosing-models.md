# Choosing models
> [!TIP]
> I've found that the less quantized the model is the better and more coherent the results are.<br>Quantizations below IQ4 tend to make a lot more grammar errors, <br>See [Artefact2](https://gist.github.com/Artefact2)'s thoughts on it [here](https://gist.github.com/Artefact2/b5f810600771265fc1e39442288e8ec9) and [here](https://rentry.org/llama-cpp-quants-or-fine-ill-do-it-myself-then-pt-2).

**Partially copied from Artefact2's rentry on the topic with minor edits.**<br>
We'll break it up like so: **(I)Qx_(K)_V**<br>Where:
**Type** | **Notes**
-- | --
**Qx** | Indicates a quantization of **x** bit depth.
**I**/**K** | When neither of these are present, it's a "legacy quant", basically the *original* GGUF/GGML quantization spec. Legacy quants will have every weight take up exactly **x** bits. Usually only 4-bit legacy quants are made anymore because they're pretty fast owing to having to do less math to get the final weights back.<br>Only **I** or **K** will be present at a time, and either will mean that the average bit depth\* will be higher than **x**, but not by more than ~0.5. They basically take different approaches to the quantization process. "**I**" means that it uses what's called an "importance matrix" to boil down the weights, "**K**" does so by grouping together "blocks" of weights into "super-blocks". You don't need to worry too hard about what all that means, just know that for the same value **x**, **IQ** quants are generally preferred over **K**.<br>
**V** | A discriminator that usually communicates how far from **x** the average bit depth is.

For **IQ** quants, the smallest is **XXS** (**x**+0.06), and the largest is **M**.<br>For **K** quants, the smallest is sometimes simply **K** (with no final letter), and then **S**, **M**, and **L** exist. **L** is at most **x**+0.56 and usually ~**x**+0.5. Note that for both **IQ** and **K** quants, there won't be every size variant at every available bit weight as some combinations were found to be mostly redundant by the [llama.cpp](https://github.com/ggml-org/llama.cpp) developers.<br>For legacy quants, **V** will be a number, in that case it simply indicates a variant on the old quantization technique, and they will be comparable to each other and you should basically just grab whichever is smaller, if you use these at all.

A couple others you probably want to know about:
**Type** | **Notes**
-- | --
**NL** (as **V**) | "Non-Linear", a way to provide a 4-bit quantization for certain types of models with weird layouts. If a workable 4-bit quant is available, you probably want to use that instead.
**i1**- (at the start) | An affectation by HuggingFace user [mradermacher](https://huggingface.co/mradermacher/model_requests#what-does-the--i1-mean-in--i1-gguf), this means that the importance matrix is an original one he created.
FP | Full precision, absolutely massive. **If you can run a good model at this size, I salute you.**
<!--BF | need to check what this thing is actually called.-->

**Organized by size, *not* quality. I personally try to use either IQ4 or Q4_K_M whenever possible, and higher quants if my GPU can fit it.**
<!--I think Q4 started being the standard somewhere around the Llama2 era - will check later.-->
**Imatrix Quant Type** | **Notes**
-- | --
i1-IQ1_S | for the desperate
i1-IQ1_M | mostly desperate
i1-IQ2_XXS | 
i1-IQ2_XS | 
i1-IQ2_S | 
i1-IQ2_M | 
i1-Q2_K_S | very low quality
i1-Q2_K | IQ3_XXS probably better
i1-IQ3_XXS | lower quality
i1-IQ3_XS | 
i1-Q3_K_S | IQ3_XS probably better
i1-IQ3_S | beats Q3_K\*
i1-IQ3_M | 
i1-Q3_K_M | IQ3_S probably better
i1-Q3_K_L | IQ3_M probably better
i1-IQ4_XS | 
i1-Q4_0 | fast, low quality
i1-Q4_K_S | optimal size/speed/quality
i1-Q4_K_M | fast, **recommended**
i1-Q4_1 | 
i1-Q5_K_S | 
i1-Q5_K_M | 
i1-Q6_K | practically like static Q6_K

Static Quant Type | Notes
-- | --
Q2_K | 
Q3_K_S | 
Q3_K_M | lower quality
Q3_K_L | 
IQ4_XS | 
Q4_K_S | fast, recommended
Q4_K_M | fast, recommended
Q5_K_S | 
Q5_K_M | 
Q6_K | very good quality
Q8_0 | best quality
FP16/32 | good luck

(sorted by size, not necessarily quality. IQ-quants are often preferable over similar sized non-IQ quants)