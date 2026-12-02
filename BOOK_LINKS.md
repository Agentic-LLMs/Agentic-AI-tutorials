# GitHub links in the book

All links to `github.com` and `*.github.io` in the LaTeX source of *Agentic LLMs* (Springer, first edition), in chapter order. The **In this repo** column says where a copy of the content lives in this repository.

Status was checked on 2026-12-02.

## Links in the chapter text

| Chapter | File:line | Link | In this repo | Notes |
|---|---|---|---|---|
| 2 Foundations of Language Modeling | `part1/02_lang.tex:518` | https://poloclub.github.io/transformer-explainer/ | — | Interactive website, not a repository |
| 5 Case Study 1: Building LLMs from Scratch | `part1/05_case1_scratch.tex:55` | https://github.com/karpathy/nanochat | [`case1/nanochat/`](case1/nanochat) | |
| 5 Case Study 1 | `part1/05_case1_scratch.tex:94` | `git@github.com:karpathy/nanochat.git` (clone command) | [`case1/nanochat/`](case1/nanochat) | |
| 6 Multi-step Reasoning in LLMs | `part2/06_reasoning.tex:582` | https://github.com/ysymyth/ReAct | [`case2/ReAct/`](case2/ReAct) | |
| 6 Multi-step Reasoning in LLMs | `part2/06_reasoning.tex:622` | https://github.com/noahshinn/reflexion | [`case2/reflexion/`](case2/reflexion) | |
| 7 Vision, Action and World Models | `part2/07_robot.tex:384` | https://robotics-transformer2.github.io | — | Project website (RT-2 video) |
| 7 Vision, Action and World Models | `part2/07_robot.tex:1023` | https://github.com/junhyukoh/value-prediction-network | — | Commented out in the LaTeX; not printed |
| 10 Case Study 2: BALROG | `part3/10_case2_reflection.tex:46` | https://github.com/balrog-ai/BALROG | [`case2/BALROG/`](case2/BALROG) | Commented out |
| 10 Case Study 2 | `part3/10_case2_reflection.tex:129` | https://github.com/balrog-ai/BALROG | [`case2/BALROG/`](case2/BALROG) | |
| 10 Case Study 2 | `part3/10_case2_reflection.tex:150` | https://github.com/balrog-ai/BALROG/blob/main/docs/agents.md | [`case2/BALROG/docs/agents.md`](case2/BALROG/docs/agents.md) | |
| 10 Case Study 2 | `part3/10_case2_reflection.tex:179` | https://github.com/balrog-ai/BALROG | [`case2/BALROG/`](case2/BALROG) | |
| 10 Case Study 2 | `part3/10_case2_reflection.tex:340` | https://react-lm.github.io | — | ReAct project website |
| 10 Case Study 2 | `part3/10_case2_reflection.tex:340` | https://github.com/ysymyth/ReAct | [`case2/ReAct/`](case2/ReAct) | |
| 10 Case Study 2 | `part3/10_case2_reflection.tex:340` | https://github.com/i-am-bee/beeai-framework/blob/main/python/examples/agents/react.py | [`case2/beeai-react/react.py`](case2/beeai-react/react.py) | Single file only |
| 10 Case Study 2 | `part3/10_case2_reflection.tex:351` | https://github.com/noahshinn/reflexion | [`case2/reflexion/`](case2/reflexion) | |
| 11 How Agents Use Tools | `part4/11_tools_niki.tex:202` | https://github.com/modelcontextprotocol/python-sdk | — | Library pointer ("might be interesting to check out"); not copied |
| 11 How Agents Use Tools | `part4/11_tools_niki.tex:392` | https://colab.research.google.com/github/Agentic-LLMs/Agentic-AI-tutorials/blob/main/tools_tutorial.ipynb | [`tools_tutorial.ipynb`](tools_tutorial.ipynb) | Already in this repo |
| 12 Search and Retrieval | `part4/12_retrieval_niki.tex:631` | https://colab.research.google.com/github/Agentic-LLMs/Agentic-AI-tutorials/blob/main/rag_tutorial.ipynb | [`rag_tutorial.ipynb`](rag_tutorial.ipynb) | Already in this repo |
| 14 Case Study 3: Multi-Agent Diagnosis | `part4/14_case3_assist.tex:70` | https://github.com/Agentic-LLMs/Agentic-AI-tutorials/tree/main/case3 | [`case3/`](case3) | Already in this repo |
| 18 Case Study 4: Simulating Societies | `part5/18_case4_societysim.tex:32` | https://github.com/DorotaMoravcikova/agentic-llm-course-excercises | [`case4/`](case4) | |
| 18 Case Study 4 | `part5/18_case4_societysim.tex:134` | https://github.com/DorotaMoravcikova/generative_agents/tree/course-exercises | [`case4/`](case4) | **Broken:** the `course-exercises` branch no longer exists. The course-exercises repo above contains everything needed. |
| 18 Case Study 4 | `part5/18_case4_societysim.tex:142` | https://github.com/DorotaMoravcikova/generative_agents/tree/course-exercises/course | [`case4/course/`](case4/course) | Inside a `comment` block; also broken |
| 19 Synthetic Data Generation | `part6/19_synthetic.tex:9` | https://github.com/burtenshaw/training-agents | — | LaTeX comment only; not printed |

The `Assignments/` folder (not included in `agenticbook.tex`) repeats the links of Case Studies 1, 2 and 4: `Ass_case1.tex:82,118`, `Ass2Reasoning.tex:39,62,77`, `Ass4_societysim.tex:30,134,141`.

## Links in the bibliography

These are cited references, not code used in the book, so they are not copied.

| Key | Bib file | Link | Cited in |
|---|---|---|---|
| `olah2015understanding` | `agenticbook.bib` | http://colah.github.io/posts/2015-08-Understanding-LSTMs/ | Ch. 2 (figure credits) |
| `godoy_dl_visuals` | `refs.bib` | https://github.com/dvgodoy/dl-visuals | Ch. 2 (figure credit) |
| `labonne2023llmcourse` | `case.bib` | https://github.com/mlabonne/llm-course | Ch. 5 |
| `weng2021diffusion` | `agenticbook.bib` | lilianweng.github.io | Ch. 7 |
| `Chase_LangChain_2022` | `agenticbook.bib` | https://github.com/langchain-ai/langchain | Ch. 11 |
| `browser_use2024` | `agenticbook.bib` | https://github.com/browser-use/browser-use | Ch. 11 |

A few more GitHub URLs appear only inside `abstract` fields of bib entries (vLLM, ChatDev, PromptSource, neulab/data-agora, MoMIA, Awesome-Data-Efficient-LLM). They are not printed in the book.
