close all;
clear all;
Fosc=250.0*1e6; %245.76*1e6
Fs=Fosc/2;%(245.76*1e6)/2;%8000
NoofSamples=128;
FFTsize=2*NoofSamples;
NoofFFTCores=4;
%FreqinOneBin=Fs/FFTsize;
A=1.25;
RampaSayisi=2;
complex_signal=0;
% For dongusu ile degistirilecekler
SNR_dB=+2; %dB;
Fc=[25 30 35]*1e6; %12.5*1e6;%Fs/4;
BW=[15 20 25]*1e6;
%alpha=15:5:60;
%theta=90-alpha; %alpha; %90-alpha;
%BW=FreqinOneBin*32;
Tm=19.4e-6;
RampTypeStrings = {'RampDown', 'RampUp'};
%lengththeta = length(theta);

% Sinyale ait dosyanın ismi icin gerekli bilgilerin uretimi
fmcw_Fs=floor(Fs/1e6);
fmcw_Tm=floor(Tm*1e6);% =NoofSamples

SignalType_Normal=0;
SignalType_NoiseOnly=1;
SignalType_9dB=2;
SignalType=SignalType_Normal;

MidSampleType_Intpo=0;
MidSampleType_Ups=1;
MidSampleType=MidSampleType_Ups;

if SignalType==SignalType_NoiseOnly
    sigNum_Range= 1:1;
    SNR_dB_Range=-100:-1:-100;
    TopFolderStr='D:\Tez_mat_dosyalari\FMCW_NOISEONLY';
elseif SignalType==SignalType_9dB
    sigNum_Range = 1:lengththeta;
    SNR_dB_Range=9:3:9;
    TopFolderStr='D:\Tez_mat_dosyalari\FMCW_9dB';
elseif SignalType==SignalType_Normal
    Fc_Range=1:length(Fc);
    %sigNum_Range = 1:lengththeta;
    BW_Range=1:length(BW);
    RampType_Range=1:1:2;
    SNR_dB_Range=+2:-2:-10;
    TopFolderStr='D:\Tez_mat_dosyalari\FMCW';
    rnloopidx_Range=1:25;
end

if MidSampleType==MidSampleType_Intpo
    MidSampleStr='INTPO';
elseif MidSampleType==MidSampleType_Ups
    MidSampleStr='UPS';
end

if complex_signal==0
    SigComplexityStr='RealSignals';
elseif complex_signal==1
    SigComplexityStr='ComplexSignals';
end

for sigNum = sigNum_Range
	%Sinyalin real/complex olusuna ve chirp degerine gore klasorun ilk isminin belirlenmesi
%     if complex_signal==0
%        txt0 = ['D:\Tez_mat_dosyalari\FMCW_RealSignals\S',num2str(theta(sigNum)),'_100\SNR_'];
%     elseif complex_signal==1
%        txt0 = ['D:\Tez_mat_dosyalari\FMCW_NOISEONLY_ComplexSignals\S',num2str(theta(sigNum)),'_100\SNR_'];
%     end
%     
%     if MidSampleType==MidSampleType_Intpo
%         txt3 = ['D:\Tez_mat_dosyalari\FMCW_NOISEONLY_WDS_INTPO\WD_S',num2str(theta(sigNum)),'_100\SNR_'];
%     elseif MidSampleType==MidSampleType_Ups
%         txt3 = ['D:\Tez_mat_dosyalari\FMCW_NOISEONLY_WDS_UPS\WD_S',num2str(theta(sigNum)),'_100\SNR_'];
%     end
    txt0 = [TopFolderStr, '_', SigComplexityStr, '\S',num2str(theta(sigNum)),'_100\SNR_'];
    txt3 = [TopFolderStr, '_WDS_', MidSampleStr, '\WD_S',num2str(theta(sigNum)),'_100\SNR_'];

    for SNR_dB=SNR_dB_Range
        % Klasorun ilk ismine sinyalin SNR_dB degerine gore ek yapilmasi
        txtReadFolder = [txt0 num2str(SNR_dB) 'dB'];
		txtWriteFolder = [txt3 num2str(SNR_dB) 'dB'];
        mkdir(txtWriteFolder);
		dWD = dir(txtReadFolder);
		ltWD = length(dWD);
		
        for rnloopidx=3:(ltWD) % From 3 onwards to avoid directories
			disp(['WVD Image Generation for Signum:' num2str(sigNum) ' SNR_dB:' num2str(SNR_dB) ' rnloopidx:' num2str(rnloopidx)]);
			%disp(['Processing ' num2str(rnloopidx-2) ' out of ' num2str(ltWD-2) ' files']);
			% Reading the test signal
			txt2 = [txtReadFolder '\' dWD(rnloopidx).name];
			load(txt2)
            %xwoN_vhdl=round((xwoN*8191)/1.25);
			%sig = I+1i*Q;           % Signal=I+jQ
			%xwN=xwoN+noise; % add noise
            xwN=xwoN;%+noise; % dont add noise
            % if size(sig,2) < 1024;
                % sig = [sig; zeros(1024-size(sig,1),1)];
            % end
            % fax = linspace(0,fs,length(sig));
            % tax = linspace(0,length(sig)/fs,length(sig));
            % % CALLING pwvd_yt_v2
            % [out1,T,F] = pwvd_yt_v2(sig,fs,1024,1024,0);
            % out1 = flipud(out1);
			
			%% WVD icin eksenlerin hesaplanması
			[N, xcol] = size(xwN);
			if N<xcol
				xwN=xwN.';
				N=xcol;
			end
			
			%WD=zeros(N,N);
			%t=(1:2*N)/Fs; ara örnekler de gösterilecekse bu kullanılır
            t=(1:N)/Fs; % t=(0:N-1)/Fs; olması gerekmiyor mu?
            %f=(1:2*N)*Fs/(2*N); imaginary part gosterilecekse bu kullanılır
            f=(1:N)*Fs/(2*N); % f=(0:N-1)*Fs/(2*N); olması gerekmiyor mu?

            if MidSampleType==MidSampleType_Intpo
                sig=xwN;
                fs=Fs;
                [out1,T,F] = pwvd_yt_v2_Kani(sig,fs,1024,1024,0);
                out1_fud = flipud(out1);
                
%                 %% N kadar ornek icinde interpolasyon uygulanıyor
%                 xwNintpo=zeros(2*N,1);
%                 for idxsample=1:N-1
%                     xwNintpo(2*idxsample-1)=xwN(idxsample); %Tekil ornekler gercek ornekler
%                     xwNintpo(2*idxsample)=(xwN(idxsample)+xwN(idxsample+1))/2; 
%                 end
%                 xwNintpo(2*N-1:2*N)=xwN(N); %for dongusu hata vermesin diye sinir degerler sonra yaziliyor
%                 x=xwNintpo;
% 
%                 WDintpo_prefft=zeros(2*N,2*N);
%                 for ti=1:2*N % ti=1:N/2 arasi olursa sonuclar anlamli olmuyor
%                     taumax =min([ti-1, 2*N-ti, N-1]);
%                     tau=-taumax:taumax;
%                     x_t_plus_tau=x(ti+tau);
%                     conj_x_t_minus_tau=conj(x(ti-tau));
%                     %WD_row_idx=tau-tau(1)+1; Orjinaldeki bu satir FFT sonuclarini real cikarmiyor
%                     WD_row_idx=tau+N+1; % FFT sonuclarinin real cikmasi icin boyle olmali
%                     WDintpo_prefft(WD_row_idx, ti) = x_t_plus_tau.*conj_x_t_minus_tau;
%                 end
% 
%                 WDintpo_withimagpart=2.*fft(WDintpo_prefft,FFTsize);
%                 WDintpo=WDintpo_withimagpart(1:FFTsize/2,:);
% %                 %WDintpo=2.*fftshift(fft(WDintpo));
% %                 if max(max(imag(WDintpo)))>1
% %                     silfordebug=1;
% %                 end
% %                 disp(['imagWDintpomax: ' num2str(max(max(imag(WDintpo))))]); % imajinel max 0'a cok yakin olmali
% %                 [WDintporowsize, WDintcolumnsize]=size(WDintpo);
% %                 disp(['size of WDintpo image: ' num2str(WDintporowsize) 'x' num2str(WDintcolumnsize)]);
%                 fftidxs=round(1:length(WDintpo)/NoofFFTCores:length(WDintpo));

                fftidxs=round(1:length(out1)/NoofFFTCores:length(out1));
                Sintpo=out1_fud(:,fftidxs);
                
                %Sintpo=WDintpo(:,fftidxs);
                real_Sintpo=real(Sintpo);

                txt4 = [txtWriteFolder '\' dWD(rnloopidx).name];
                save(txt4,'real_Sintpo','f','t');
            elseif MidSampleType==MidSampleType_Ups
                sig=xwN;
                fs=Fs;
                [out1,T,F,outinput_vhdl_only] = pwvd_yt_v2_Kani_ups_PILOT(sig,fs,1024,1024,0);
                out1_fud = flipud(out1);
                
%                 %% N kadar ornek içinde ornekler ikili olarak upsample ediliyor
%                 xwNups=zeros(2*N,1);
%                 for idxsample=1:N
%                     xwNups(2*idxsample-1:2*idxsample)=xwN(idxsample); %Tekil ornekler gercek ornekler
%                 end
%                 x=xwNups;
% 
%                 WDups_prefft=zeros(2*N,2*N);
%                 for ti=1:2*N % ti=1:N/2 arasi olursa sonuclar anlamli olmuyor
%                     taumax =min([ti-1, 2*N-ti, N-1]);
%                     tau=-taumax:taumax;
%                     x_t_plus_tau=x(ti+tau);
%                     conj_x_t_minus_tau=conj(x(ti-tau));
%                     %WD_row_idx=tau-tau(1)+1; Orjinaldeki bu satir FFT sonuclarini real cikarmiyor
%                     WD_row_idx=tau+N+1; % FFT sonuclarinin real cikmasi icin boyle olmali
%                     WDups_prefft(WD_row_idx, ti) = x_t_plus_tau.*conj_x_t_minus_tau;
%                 end
% 
%                 WDups_withimagpart=2.*fft(WDups_prefft,FFTsize);
%                 WDups=WDups_withimagpart(1:FFTsize/2,:);
%     % 			%WDups=2.*fftshift(fft(WDups));
%     % 			if max(max(imag(WDups)))>1
%     % 				silfordebug=1;
%     % 			end
%     % 			disp(['imagWDupsmax: ' num2str(max(max(imag(WDups))))]); % imajinel max 0'a cok yakin olmali
%     % 			[WDupsrowsize, WDupscolumnsize]=size(WDups);
%     % 			disp(['size of WDups image: ' num2str(WDupsrowsize) 'x' num2str(WDupscolumnsize)]);
%                 fftidxs=round(1:length(WDups)/NoofFFTCores:length(WDups));

                fftidxs=round(1:length(out1)/NoofFFTCores:length(out1));
                Sups=out1_fud(:,fftidxs);

                %Sups=WDups(:,fftidxs);
                real_Sups=real(Sups);

                txt4 = [txtWriteFolder '\' dWD(rnloopidx).name];
                save(txt4,'real_Sups','f','t');
            end
        end
    end
end
fft513=flipud(real_Sups(:,513));
[maxs_val,maxs_satir]=(max(real_Sups));
[mins_val,mins_satir]=(min(real_Sups));

wigX1_outinput_vhdl_only = (fft((outinput_vhdl_only)));
figure;
plot(real(wigX1_outinput_vhdl_only));
title('wigX1 - outinput vhdl only');

outinput_vhdl_only_fftshifted=fftshift(outinput_vhdl_only);
wigX1_fftshifted_outinput_vhdl_only = fft(outinput_vhdl_only_fftshifted);
figure;
plot(real(wigX1_fftshifted_outinput_vhdl_only));
title('wigX1 - fftshifted outinput vhdl only');

xn_re_regarray_latched_fpga=load('D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA\xn_re_regarray_latched.txt');
xn_re_series_fpga=load('D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA\xn_re_file.txt');
xk_re_series_fpga=load('D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA\xk_re_regarray.txt');

diff_xk_re_from_fft513=xk_re_series_fpga(1:1024)-fft513;
figure;
plot(diff_xk_re_from_fft513);
title('diff xk re from (real wigX1 fftshifted outinput vhdl only = fft513)');

if xwN == xn_re_regarray_latched_fpga
    uyari_xwnler_esit=1;
end;
if outinput_vhdl_only_fftshifted == xn_re_series_fpga
    uyari_xn_re_series_esit=1;
else
     [rows,cols] = find(outinput_vhdl_only_fftshifted == xn_re_series_fpga);
end;

save('D:\Projeler\Projeler_SVN_sync\LPI_Waveforms_FPGA\WVD_Matlab_Results','xwN','outinput_vhdl_only_fftshifted','fft513');