# The private museum catalogue — individual evidence

Evidence worksheet for *The private museum catalogue* PDF. The section numbers match the handout.

## 1. Start Floci and connect the local clients

**Predict.** How will you check that Floci is healthy? Which client will show that the cluster exists, and which will show that its node is Ready?

- Docker will show that Floci is running and healthy, without any errors, AWS CLI will show that the cluster exists, and kubectl will show that the node is ready.

| Check | What I observed |
| --- | --- |
| Floci service status and published address | `Up (healthy)`, published at `127.0.0.1:14566` |
| AWS profile, endpoint and initial user pool count | Profile `museum-local`, endpoint `http://127.0.0.1:14566`, 0 user pools (the cluster list was also empty) |
| EKS cluster name and status after creation | `museum-lab`, `CREATING` first and then `ACTIVE` after the wait |
| Kubernetes context, API address and node status | Context `museum-local`, API `https://127.0.0.1:16550`, `/readyz` gave `ok`, one node `Ready` and CoreDNS rolled out. The API port was open on all interfaces (`0.0.0.0:16550`), not only on `127.0.0.1` (see section 5) |
| Catalogue image tags available inside the node | `museum-catalogue:v1`, `museum-catalogue:v2` and `museum-gate:v7.9.0`. The first try failed (see section 5), so I built them to `.tar` files and imported them |

Why do AWS CLI and kubectl use different ports on the same laptop? 

- Because they talk to two different programs. AWS CLI talks to Floci, which simulates AWS, on a specific port (this one being 14566). And, on the other hand, kubectl talks to the Kubernetes API of the node, which is another container, on another port (and this one 16550). Floci and the node can't listen on the same port of my laptop, so each one has its own. Floci created the cluster, but after that kubectl talks to the node directly.

## 2. Connect Nginx to an internal Service

**Predict.** If the Service selector matched no Pods, what would you expect to find in its list of ready endpoints?

- The list would be empty, no Pod has the label that the Service is looking for, so there is no Pod to send the traffic to, and the request would fail. It would stay like this until a Pod with the right label is ready, for example after fixing the label.

| Check | What I observed |
| --- | --- |
| Deployment readiness and image tag | `successfully rolled out`, 2 of 2 Pods `1/1 Running`, both with `museum-catalogue:v1` |
| Catalogue Service type, port and target port | `ClusterIP`, port `80`, target port `http`, which is `8080` in the Pod |
| Pod labels and the Service selector that matched them | Both Pods have the label `app=catalogue`, and the Service selector is also `app=catalogue` |
| Each ready Pod address and its matching Service endpoint address | The two Pods are `10.42.0.8` and `10.42.0.9`, and the Service endpoints are `10.42.0.8:8080` and `10.42.0.9:8080`, so both Pods match |

## 3. Give the invited researcher access

**Predict.** Who can create an account? Which address should receive the sign-in response, and which path should open next when the researcher starts from the PDF bookmark?

- Only an administrator should be able to create accounts, nobody can sign up alone and the researcher signs in on Floci (`127.0.0.1:14566`), not on the gate. After the sign-in, the browser goes back to the gate callback (`127.0.0.1:18080/oauth2/callback`) with a code, and then it opens the PDF again. And, on the other hand, the gate changes the code for the token by itself, from inside the cluster, so it uses `floci:4566`. If it used `127.0.0.1`, it would be calling itself, where there is no Floci, so it would fail.

| Check | What I observed |
| --- | --- |
| Pool invitation policy, guest status and action that made the account ready | The pool `museum` has `InviteOnly: true`, so only an admin can create users. The guest `museum-guest` is `CONFIRMED` and enabled. The step that made it ready was `admin-set-user-password --permanent`, because before that I didn't have any password to sign in with. In Floci the status was already `CONFIRMED` before setting the password. |
| Registered client grant, scopes and callback | Grant `code`, scopes `openid` and `email`, and the callback is `http://127.0.0.1:18080/oauth2/callback`, the same as I predicted. |
| Gate readiness and Service types for the gate and catalogue | The gate is ready (1 of 1). The two Services are `ClusterIP` (the catalogue on port `80` and the gate on port `8080`), so I can only reach them from inside the cluster, or with the port-forward. |
| Direct PDF request in an empty profile, including the first response and sign-in path | The PDF gave a `302`, and it sent me to Floci, first to `/cognito-idp/oauth2/authorize` (`302`) and then to the sign-in page `/cognito-idp/login` (`200`). The PDF path was saved in the login URL, so the gate knows where to send me back. |
| Incorrect password, including the outcome and whether the PDF was accessible | The login gave `400` and it said "Incorrect username or password". I stayed on the sign-in page, without the PDF. |
| Successful sign-in, including the callback path, final path and document status | The login gave `302`, then it went to the gate callback `/oauth2/callback` (`302`), and then back to `/objects/field-card.pdf` with `200`. So I ended on the same PDF I opened at the start. |
| PDF response headers (`Content-Type`, `X-Catalogue-Release`) and one detail read from the field card | `Content-Type: application/pdf` and `X-Catalogue-Release: v1`. The field card is `Q.17.04` (Needle Inlet), which is a folded sounding chart. And the index at `/` said `v1`. |

Which request did the browser send to Floci? Which request did the gate send from inside Kubernetes? Explain how the token issuer and the token exchange endpoint appear in your configuration.

- The browser did the login on Floci (`127.0.0.1:14566`), and it opened the login page and sent my password. The gate changed the code for the token by itself, from inside the cluster, so it called Floci on `floci:4566`. To do this it uses the client secret, so Floci knows it is really the gate. In `gate.env` the issuer uses `127.0.0.1:14566`, because the gate doesn't call it, it only checks that the token says it comes from there. And for the token address it's the opposite, it uses `floci:4566` because the gate really calls it.

## 4. Publish and restore an edition

| Stage | Predicted image and visitor outcomes | Observed Pod image and Deployment revision | Index edition and signed-in PDF status / release header | Fresh visitor status and destination path |
| --- | --- | --- | --- | --- |
| Initial release | Image `museum-catalogue:v1`, so the PDF comes from v1 and `X-Catalogue-Release` says `v1`. A signed-in visitor gets the PDF. A visitor with an empty profile is sent to sign in first | Pod image `museum-catalogue:v1` (both Pods), Deployment revision `1` | Index says `v1`. Signed-in PDF `200` with `X-Catalogue-Release: v1` | `302` to Floci, ending on the sign-in page `/cognito-idp/login` |
| Update | Image `museum-catalogue:v2`, so `X-Catalogue-Release` says `v2`. A signed-in visitor gets the same PDF, but from v2. A visitor with an empty profile is sent to sign in first | Pod image `museum-catalogue:v2` (both Pods), Deployment revision `2` | Index says `v2` with the new sentence about the sheltered landing. Signed-in PDF `200`, `application/pdf` with `X-Catalogue-Release: v2` | `302` to Floci, ending on the sign-in page `/cognito-idp/login` |
| Rollback | Image `museum-catalogue:v1` again, because a rollback goes back to the version before, so `X-Catalogue-Release` says `v1`. I think the Deployment will be at revision `3`. A signed-in visitor gets the PDF from v1. A visitor with an empty profile is sent to sign in, because they still don't have a session | Pod image `museum-catalogue:v1` (both Pods), Deployment revision `3`. The history only showed revisions `2` and `3`, because revision `1` came back as `3` | Index says `v1` again, with the old text and without the sheltered landing sentence. Signed-in PDF `200`, `application/pdf` with `X-Catalogue-Release: v1` | Sent to the Floci sign-in page, without the PDF |

Which visitor observation establishes that the earlier edition served the PDF again? Which observation establishes that the bookmark still required sign-in? If the first response after a rollout differed from a later one, describe both.

- The PDF headers after the rollback said `X-Catalogue-Release: v1`, and the index said `v1` again, so the earlier edition was serving the PDF. In the Guest profile the bookmark went to the Floci login page and not to the PDF, so it still needed sign-in. Right after each rollout there was still one old Pod closing, and a few seconds later only the new ones were left. But in the browser I always got the new edition the first time, I never saw the old one.

## 5. Clean up and submit

- **Clean checkout.** Give the working directory, guide sections in execution order, and any commands or changes specific to your run. Explain how to regenerate the local configuration.

  I ran everything from `phase-2/starter` (the folder with `compose.yaml`), in this order: 1.1 to 1.7, 2, 3.1 to 3.4, 4.1, 4.2 and 5. I used two terminals in section 4, one for the port-forward and one for the commands, and I ran the 1.2 block in both.

  Changes from my run:
  - I ran the lab in `bash` (my default shell is zsh). My kubectl is v1.37, not v1.32, and it worked.
  - Step 1.4: I disconnected the node from `bridge` and restarted it. The API port was then `0.0.0.0:16550`, not `127.0.0.1:16550`, also after a second restart. Floci creates this container, so I couldn't change it.
  - Step 1.7: the builds failed with my Docker Desktop (`"rewrite-timestamp" conflicts with "unpack"`). I saved each edition to a `.tar` file in `.lab/` and imported it into the node, and for the gate I used `docker save --platform linux/arm64`:

    ```
    docker build --provenance=false --build-arg SOURCE_DATE_EPOCH=0 \
      --output type=docker,dest=.lab/catalogue-v1.tar,rewrite-timestamp=true \
      --build-arg RELEASE=v1 -t museum-catalogue:v1 catalogue
    docker exec -i floci-aws-eks-museum-lab ctr -n k8s.io images import --local - < .lab/catalogue-v1.tar
    docker save --platform linux/arm64 museum-gate:v7.9.0 \
      | docker exec -i floci-aws-eks-museum-lab ctr -n k8s.io images import --local -
    ```

    (the same for `v2`). With a Docker that doesn't use the containerd image store, the commands from the guide should work as they are.

  How to regenerate the local configuration: all the local files (the kubeconfig, the AWS profile, the IDs and the cookie key) are in `.lab/`, which is not in Git. And, on the other hand, the completed templates in `tasks/` are in Git, without any secret or ID. So a classmate only has to follow the guide from the start, the 1.2 block creates `.lab/` again and the next steps fill it. Every run gives new IDs and secrets, so `gate.env` has `@POOL_ID@` instead of a real ID, and step 3.3 puts the new one.

- **Cleanup.** What did the cluster listing and Docker checks show after teardown?

  `delete-cluster` gave `DELETING`, and after the wait the cluster list was empty (`"clusters": []`). `docker compose down --volumes` removed the Floci container, the `museum-lab-net` network and the `museum-lab_floci-data` volume. After that, `docker ps -a` and `docker volume ls` with `name=museum-lab` showed nothing. Then I deleted `.lab/` with `rm -r .lab`.

- **AIAS 3 declaration.** State any tool used, its task, how you checked its output, and what you accepted or changed. If you used no AI, say so.

  I used Claude (Claude Opus 5.5).

  For the lab, Claude explained each step and command to me before I ran it, in order to understand the concepts applied in the lab, also, those concepts that I didn't fully understand, I clarified with Claude. I ran all the commands myself, in my terminal and my browser.

  For the templates, in each input, I asked Claude for the basic structure it has and what possible words or input could go there, and after that, all the choices in the templates, like the labels, the Service type or the URLs of the gate, I made them myself, I wrote the text inside the templates.
  
  For the errors, Claude helped me understand the build error and the 0.0.0.0 port, and suggested the fix for the build (saving the images as .tar files). I checked it worked with crictl images, where the three images were there in the node and everything was fine.
  
  For the text, all the predictions and answers were mine, I told Claude in Catalan and without precision, and then, I asked Claude to help me put that in English and to write it clear in the EVIDENCE.md, all coming from what I explained to Claude beforehand. I reviewed it and corrected it if there was something that I didn't say in Catalan in the chat, so that in the EVIDENCE.md there are only things that I understood correctly and explained to Claude about the lab in Catalan.